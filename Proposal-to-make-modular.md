This page will describe the idea by writing some example code that should be intuitive to read.

So you have an application that wants to show a BIM model in 3D, 1 orthogonal top-view and a Tree view. You are using some GUI framework (say ExtJS) and need a seamless integration in terms of look&feel.

A few notes:
- No namespaces have been used to save space in the example code, all classes will be namespaced
- No module-management has been used, will probably be something like requirejs, this example is really only to show the structure of the classes and how to use them

Create a "central" BimSurfer object, within this object you can load multiple models, but all views are considered to be a view of the all models combined. You can of course create multiple BimSurfer objects, in this case we'll use just one.



```
var bimSurfer = new BimSurfer();
```

Create an ExtJsTree object, this object will have to be defined by the user if there is no example implementation. We intend to make 2 implementations, a Jquery/Bootstrap one and a Dojo version.
```
var tree = new ExtJsTree(treeModel);
$(body).append(tree.getDomElement()); // Something like that
```

Create a 3D viewer based on SceneJS. There might be more implementations, for example a ThreeJS one.
```
var viewer = new SceneJsViewer(bimSurfer);
```

Create a ModelLoader, this one uses BimServer, in theory you can create your own ModelLoader that for example loads the data from a file/stream and parses IFC. A ModelLoader is responsible for loading the objects and their properties (things like IfcWall and the Name, GlobalId etc...).
```
var modelLoader = new BimServerModelLoader(bimServerApi);
viewer.setModelLoader(modelLoader);
```

A ModelLoader should have the following functions:
```

```

Create a GeometryLoader, this one uses BimServer, in theory you can create your own GeometryLoader that for example loads the data from a file/stream. This BimServer implementation uses WebSockets
```
var bimServerGeometryLoader = new BimServerGeometryLoader(bimServerApi);
viewer.setGeometryLoader(bimServerGeometryLoader);
```

So far we have not loaded any model-data or geometry. The idea is that the Components are responsible for triggering the loading of data, so that we do not load too much. For example if there is a view that shows the available types (Wall, Window etc...), and the user clicks on Wall, only the walls have to be loaded. Of course there will be implementations that just load the whole model on initialization, that's fine, but we want to allow for more fine-grained control in favor of performance (which actually _is_ an issue in browser-based viewers).

Example of a 3D viewer (this interface is generic for all components)
```
function SceneJsViewer(){
  // A new revision is loaded, a 3D viewer might create a few scenegraph nodes to make sure objects belonging to a certain project/revision are grouped
  this.loadModel = function(modelId){};

  // Unload a complete revision, this for example happens when a user uploads a new revision, we have to unload the old one first, then load the new one
  this.unloadModel = function(modelId){};

  // Visibility of a list of objects is changed, this is done with a list for performance reasons, sometimes 1000s of objects change visibility at once
  this.objectVisibilityChanged = function(objects){};

  // A new node was selected, origin is a reference to the component from where the event originated
  // groupId is generic name, typically a BIMserver "roid" will be used to group objects per revision
  this.selectedPrimary = function(modelId, object){};

  // A node was deselected
  this.unselectedPrimary = function(modelId, object){};

  // A list of objects was selected to be included in the secondary selection, previous objects in the secondary selection are also still selected
  this.selectedSecondary = function(objects){};

  // A list of objects was removed from the secondary selection
  this.unselectedSecondary = function(objects){};

  // Cleanup
  this.close = function(){};
}
```

The object's used in some of the calls in the previous code section should have the following properties:
```
transient: {
  mode: 0(visible) | 1(half-visible) | 2(hidden)
},
getOid: function(){} // Return the unique identifier of this object, can for example be ExpressID, or BIMserver ObjectID
```

The transient object contains properties that are considered to be short-lived (e.a. not stored in a database).
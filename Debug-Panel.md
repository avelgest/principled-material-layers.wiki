
<img align="right"
src="https://user-images.githubusercontent.com/111190478/193392516-c9214955-b395-44a6-80e0-52b45b43e9c1.jpg"
alt="Debug Panel"
/>

This panel contains various operators which may be helpful when
troubleshooting or debugging.

**View Stack Node Tree** - Opens the internal node tree of the layer stack
in any available Shader Editor. Note that the node tree is frequently rebuilt
so any changes made to it are likely to be lost.

**Rebuild Node Tree** - Rebuilds the layer stack's internal node tree.

**Reload Active Layer** - Reloads the canvas image from the image that stores 
the layer data. This is only for layers that pack their data in images shared 
with other layers.

**Msgbus Resubscribe** - Resubscribes all bpy.msgbus subscriptions of the active
layer stack. If e.g. adding/removing layers or changing the blend modes stop working
properly then this may fix it.

**Delete Layer Stack** - Deletes the layer stack and frees any resources used by it.
Deleting the layer stack this way is better than simply deleting the *Material Layers*
node as this way cleans-up resources and allows another layer stack to be initialized on
the same material. Note that any bake images that have not been saved to disk or packed 
will be deleted when the layer stack is deleted.
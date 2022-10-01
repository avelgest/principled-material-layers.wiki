### Bake Layer
May be toggled in the layer list of the [[Material Painting Panel]] by clicking
the *[b]* icon to the right of the layer name or in the [[Active Layer Panel]]
using the *Bake Layer* button.

Uses the bake settings in the [[Settings Panel | settings-panel#bake-settings]].

*Bake Layer* bakes all channels of a single layer's material. This can be used to improve 
performance when working with complex procedural materials. The alpha of a baked layer can still be
painted and its properties (node mask, blend modes etc.) can be edited as normal, but any changes
made to its node tree will not be visible until the bake is freed.

### Bake Layers Below
Found in the [[Material Painting Panel | material-painting-panel#bake-layers-below]].

Uses the bake settings in the [[Settings Panel | settings-panel#bake-settings]].

Bakes all layers below the active layer to a single set of images.
The baked layers will have an icon appear next to their name in the *Material Painting* panel and
any changes made to them (including painting) will only appear once the bake is freed.

### Bake Layer Stack
Found in the [[Material Painting Panel | material-painting-panel#bake-layer-stack]].

Bakes the entire layer stack to a single set of images. Whilst baked
performance improves significantly, but changes made to any part of the layer stack will only 
become visible once the bake is freed. Baking like this is useful for when the layer stack is not
currently being edited, but may be edited in the future. If the layer stack is completely finished
with *Apply Layer Stack* can be used to make the bake permanent. 

### Apply Layer Stack
Found in the [[Material Painting Panel | material-painting-panel#apply-layer-stack]].
Only becomes available once the layer stack is baked.

*Apply Layer Stack* deletes the layer stack and replaces all *Material Layers* nodes that use 
the layer stack with *Image Texture* nodes. The images used are those produced by the last 
*Bake Layer Stack* so make sure they are the correct resolution and quality first. Since this 
change is permanent it should only be done if there is no chance that the layer stack may be needed
in the future.
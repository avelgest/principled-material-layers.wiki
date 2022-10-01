## About
Principled Material Layers is a system for layering and painting materials that
use the Principled BSDF shader node. It works by adding a new node (the
*Material Layers* node) to the Shader Editor that represents a stack of material
layers with an output socket for each of the stack’s enabled channels. The
blending of the stack’s materials takes place entirely inside the nodes internal
node tree, so that the node itself can be freely connected like any other node.

Any number of materials can be added to the stack and their node trees may be
modified at any time. Materials can be painted onto the active object after
selecting a layer in the *Material Layers* tab of the Texture Paint mode 
sidebar.

## Installation
Download the latest principled_material_layers ZIP file from the [releases](../releases) 
section, then from the Add-ons section of Blender’s preferences click 
“Install...” and select the downloaded .zip file. Enable the add-on labelled 
“Material: Principled Material Layers”.

For the latest unreleased (possibly unstable) version of the add-on download 
or clone the repository and copy the "principled_material_layers" folder to Blender's 
add-ons directory.

## Initializing a Layer Stack
#### From Texture Paint mode
Select the *Material Layers* tab of the sidebar then press the *Initialize* button.
The active object must already be UV unwrapped and must have an active material in 
which to create the *Material Layers* node. The layer stack will be initialized using the
node directly connected to the *Surface* input of the *Material Output* node. To use
a different node initialize from the shader editor.
#### From the Shader Editor
With a *Principled BSDF* or a *Group* node selected press the *Initialize* button in 
the *Material Layers* tab of the Shader Editor's sidebar. As above the active object
must already be UV unwrapped. If a *Material Output* node is selected then the node 
connected to its *Surface* input will be used.

<img align="right"
src="https://user-images.githubusercontent.com/111190478/192933285-e55e159d-a902-4a4e-9009-f2550938c81c.jpg"
alt="The Initialize pop-up"
/>

### The Initialize Dialog
**Image Width/Height**<br>
The width/height of the images used for painting materials. This may be changed 
later using *Resize Layers* in the *Settings* panel.

**32-bit Float**<br>
Use 32-bit float images for paint layers.

**UV Map**<br>
The UV Map to use. This may be changed later in the *Settings* panel.

**Active Layer as Base**<br>
Initialize the first layer of the layer stack using the active material. This will 
also enable any channels that are present on the active material but not selected in
the dialog.

**Replace Shader Connections**<br>
After initialization connect connect all sockets on the *Material Layers* node to the
matching input on the shader node even if the input is already connected.

**Auto-Connect new sockets**<br>
When new channels are added to the layer stack automatically connect their newly added
sockets to the matching socket (if any) on the shader node.

**Tiled**<br>
Use tiled images (UDIMs).

**Channels**<br>
Select which channels should initially be enabled on the layer stack. Each channel will 
have a corresponding output on the *Material Layers* node that matches an input socket on 
the node that the layer stack is initialized against. Channels may be enabled/disabled 
or added/removed at any time in the [[Layer Stack Channels | layer-stack-channels-panel]] panel.



## Adding Layers/Materials
<img align="right" width=50%
src="https://user-images.githubusercontent.com/111190478/192415300-f998ec16-6529-42b6-9aeb-ce8d4d240c9b.jpg"
alt="After initialization with five channels"
/>

The [[Material Painting | material-painting-panel]] panel contains a list of the layer stack's current layers.
Initially the layer stack contains only the base layer. This is a special fill layer that 
cannot be moved, deleted, or disabled and always contains all of the layer stack's enabled channels. 

Like other layers the base layer's material can be edited by clicking the node icon to 
the right of the layer name or the *Edit Nodes* button below. This will open the layer's
material as a node group in any unpinned Shader Editor area. 

Small changes to individual channels can be made by selecting the channel in the [[Active Layer | active-layer-panel]]
panel and using the socket buttons at the bottom of the panel.
 
To add a new layer press the *+* button to the side of the layers list. 
There are currently two types of layer:
- **Paint Layers** can be painted on in *Texture Paint* mode to affect their alpha.
- **Fill Layers** act like paint layers that fill the entire object. They cannot be painted
on, but their alpha can still be affected using [[Node Masks]] and the opacity slider.

When the *+* button is pressed a new paint layer is added to the top of the layer stack. 
This layer will have default values for all channels and, since the layer has not yet been
painted on, will be entirely transparent.

A simple way to see what a paint layer's material will look like on the mesh is to press 
*Convert to Fill Layer*, which will cause it to cover the entire object, then convert it 
back to a paint layer when ready to paint.

## Painting
To paint the alpha of a paint layer select the layer in the *Material Painting* panel whilst
in *Texture Paint* mode. Painting should be done using grayscale with white increasing the
layer's alpha and black decreasing it. Note that the Erase/Add Alpha brush modes do
not modify the alpha of a material layer.

## Importing Materials
<img align="right" width=40%
src="https://user-images.githubusercontent.com/111190478/192924492-a6c1aa95-a193-4854-aa6f-4fa5ed146faf.jpg"
alt="Replacing a layer's material from the asset browser"
/>

An existing material can be used as a layer by adding a layer and using the *Replace Layer Material*
operator. Both assets and materials in the current blend file are supported.

The recommended way to import assets is by selecting the material asset in a *Asset Browser* area
and pressing *Replace Layer Material* in the *Asset Browser* sidebar (right). For local files 
and assets from small asset libraries the button in the *Material Painting* panel of *Texture Paint*
or the *Shader Editor* can be used instead.

If compatibility checking is enabled then the sockets of the material's surface shader node are matched
with the channels on the layer stack to estimate compatibility.

When replacing a layer's material the *Channels* option selects which channels of the material will
be used. The default is *Modified or Enabled* which uses any channel that is enabled in the 
[[Layer Stack Channels | layer-stack-channels-panel]] panel or that the imported material has
a non-default value for. 
See [[here | material-painting-panel#replace-layer-material]] for more information.

Note that replacing a layer's material creates a copy of that materials node tree, hence changes made
to the layer's node tree will not affect the original material and vice-versa.

## Blending/Hardness
[[Blending]] determines how a layer's channels interact with the channels of the layer below. All of
the values of the MixRGB shader node are supported and the *Custom* option allows for any 
compatible node group to be used as a blending operation.

[[Hardness]] controls how smoothly the channel transitions between values. For example *Metallic*
is often limited to being either 0 or 1, but layers frequently have alpha values between
those values. The *Binary* hardness option can fix this by treating all low alpha values as 0 and
all high values as 1. Which values are high or low depends on the hardness threshold value which 
can be set for certain hardness options.

The hardness or blending of a layer's channel may be set in the *Active Layer* panel when the layer
is selected. When a channel's hardness or blending option is set to *Default* the value for that
channel set in the *Layer Stack Channels* panel is used. 

![hardness_cmp](https://user-images.githubusercontent.com/111190478/193186614-12ac7eed-df12-4ea4-a32a-64486863a208.jpg)
*Hardness modes on all channels (left to right): Linear, Smootherstep x3, Binary*

## Baking
There are three types of [[baking]] available:
- **Bake Layer** bakes all channels of a single layer's material. This can be used to improve 
performance when working with complex procedural materials. The alpha of a baked layer can be
painted and its properties (node mask, blend modes etc.) can be edited as normal, but any changes
made to its node tree will not be visible until the bake is freed. The *B* icon in the layer list
or the *Bake Layer* button in the *Active Layer* panel can be used to bake a layer.
- **Bake Layers Below Active** bakes all layers below the active layer to a single set of images.
The baked layers will have an icon appear next to their name in the *Material Painting* panel and
any changes made to them (including painting) will only appear once the bake is freed.
- **Bake Layer Stack** bakes the entire layer stack to a single set of images. Whilst baked
performance improves significantly, but changes made to any part of the layer stack will only 
become visible once the bake is freed. Baking like this is useful for when the layer stack is not
currently being edited, but may be edited in the future. If the layer stack is completely finished
with *Apply Layer Stack* can be used to make the bake permanent. 

The settings used for the *Bake Layer* and *Bake Layers Below Active* operators can be found in
the [[Settings | settings-panel]] panel.

## Applying the Layer Stack
After baking the layer stack the *Apply Layer Stack* operator becomes available. This deletes the 
layer stack and replaces all *Material Layers* nodes that use the layer stack with *Image Texture* 
nodes. The images used are those produced by the last *Bake Layer Stack* so make sure they are the
correct resolution and quality first.
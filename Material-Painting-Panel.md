<img align="right"
src="https://user-images.githubusercontent.com/111190478/193191105-1da2885a-5d45-4fc2-a0da-4865b8855ed7.jpg"
alt="The Initialize pop-up"
/>


### The Layer List
This lists the layers by their order in the layer stack with the base layer at
the bottom. 

Layers can be renamed by double clicking on the layer's name.

There are four icons to the right of the layer name:
- The *node* icon opens the layer's material node group in any available Shader 
Editor area when clicked. This icon is grayed out if there are no available 
Shader Editors.
- The *eye* icon disables/enables the layer when clicked. The base layer cannot be
disabled.
- The *down* icon indicates that the layer is currently baked as a result of the 
*Bake Layers Below* operator. The bake must be freed using *Free Baked Layers Below* 
before changes to the layer take effect.
- The *B* icon bakes the layer's material when clicked (by calling the *Bake Layer*
operator). When the layer is baked the icon is highlighted and clicking it again 
frees the bake.

**Show Previews** - Toggles whether or not to show the layer previews in the layer 
list. If generating the previews is causing noticable pauses then you may wish to 
disable them.

**Large Icons** - Use large icons for layer previews. Large icons may cause crashes 
when undoing on some systems so are disabled by default.

### Buttons and Properties
**[+]** - Adds a new paint layer to the top of the layer stack. The layer initially 
has all the layer stack's enabled channels set to default values.

**[-]** - Removes the selected layer from the layer stack. The base layer cannot be
removed.

**Up/Down** - Moves the selected layer up or down in the layer stack. The base layer
cannot be moved.

**Opacity** - Changes the opacity of the active layer. 0 is fully transparent whilst
1 is fully opaque.

**Edit nodes** - Opens the active layer's material node tree in any available Shader
Editor (i.e. an editor without a pinned node tree). This button is grayed out if there
are no available Shader Editors.

### Replace Layer Material
<img align="right"
src="https://user-images.githubusercontent.com/111190478/193303863-f4d5eb62-438b-4310-94bd-54f86dee7701.jpg"
alt="Replace Layer Material Pop-up"
/>
Replaces the material of the active layer with a material from the current blend file or
an asset. The material should use shader node of the same (or similar) type as the node
the layer stack was initialized against (typically a *Principled BSDF* node).

For assets the recommended way to replace a material is from the sidebar of 
the *Asset Browser* area (see [[Material Painting (Asset Browser)]]).

Note that replacing a layer's material creates a copy of that materials node tree, hence changes made
to the layer's node tree will not affect the original material and vice-versa.

**Channels**
Selects which channels the layer should use after the material is replaced.
- **All Channels** - The layer will have all the layer stack's channels (including 
disabled channels).
- **All Enabled** - The layer will have all channels that are currently enabled on the
layer stack.
- **Modified or Enabled** - The layer will have all channels that are enabled on the
layer stack or are affected by the new material.
- **Modified Only** - The layer will have only channels that are affected by the new 
material (i.e. only sockets of the material's shader node that are linked or have 
non-default values).

**Auto-Enable Layer Stack Channels** - Automatically enable any channels used by the new 
material that are not already enabled on the layer stack.

**Local/Asset** - Where to import the material from. *Local* is a material contained or 
linked by the current blend file. *Asset* is a material from an asset library.

**Check Compatible** - Check the compatibility of the selected material with the layer 
stack using the number of matching sockets of material's shader node and the node the
layer stack was initialized against.

### Convert to Fill/Paint Layer
Changes the type of the active layer. A paint layer stores its alpha in a paintable image
whilst a fill layer has a fully opaque alpha. The final alpha of both layer types is affected 
by the layer's [[Node Mask|Node Masks]]/*opacity*.
The type of the base layer cannot be changed.

**Keep Image** - Appears when converting from a paint layer to a fill layer. If checked the
layer's paint image will not be deleted after it is converted. This allows the layer to 
afterwards be converted back to a paint layer without loss of data.

### Bake Layer Stack
 <img align="right"
src="https://user-images.githubusercontent.com/111190478/193313343-6ae913e4-2df1-4068-b0de-e456d01c3f1f.jpg"
alt="Bake Layer Stack Pop-up"
/>

Bakes the entire layer stack to a single set of images. Each of the layer stack's channels will
be baked to an image (or a possibly a single RGB channel of an image if *Channels Share Images*
is checked). 

After the layer stack is baked this button is replaced with *Free Layer Stack Bake*.

See the [[Baking| Baking#Bake-Layer-Stack]] section for more information.

**Samples** - The number of Cycles samples to use when baking. More samples give a higher 
quality, but slower bake.

**Use Float** - Use floating-point images for all channels. Some channels (e.g. vector
channels) always use floating-point images.

**Bake Size** - The size of image to bake to as a percentage of the size of the layer 
stacks paint layer images.

**Channels Share Images** - If checked, up to 3 scalar channels may be packed in to 
the RGB channels of a single image.

**Hide Images** - If checked, the images created by the bake will have names prefixed 
with '.' to prevent clutter.

### Bake Layers Below
Bakes all layers below the active layer to a single set of images. The bake settings 
from the [[Settings | settings-panel#bake-settings]] panel are used. All layers included
in the bake will have a *down* icon appear next to them in the layer list. Any changes 
(including painting) made to a baked layer will only be visible once the bake is freed.

### Apply Layer Stack
This button is enabled once the layer stack is baked. It deletes the layer stack and
replaces all *Material Layers* nodes that use it with *Image Texture* nodes, using
the images from the latest *Bake Layer Stack* call. This change is permanent so should 
only be done if there is no chance that the layer stack may be needed in the future.
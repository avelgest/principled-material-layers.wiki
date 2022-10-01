<img align="right"
src="https://user-images.githubusercontent.com/111190478/193320100-32b64cf9-4b3f-43c7-bb11-2d4d98b53015.jpg"
alt="The Active Layer panel"
/>

This panel relates to the currently selected layer in the *Layer List* 
of the [[Material Painting Panel]].

### Bake Layer
Bakes the material of the active layer using the settings given in the 
*Bake Settings* section of the [[Settings | settings-panel]] panel. 

See [[Baking|Baking#Bake-Layer]] for more information.

### Node Mask
A layer's alpha can also be affected using a node group as a 
[[Node Mask | Node Masks]]. The group must have a single scalar output socket
that can be used to multiply the layer's alpha. The current node mask can be
edited in an available Shader Editor by clicking the node icon to the right
of the node mask name.

**Apply Node Mask** permanently multiplies the layer's painted alpha with the
node mask. If the layer is a fill layer then the it will be converted to a paint
layer first. *Apply Node Mask* is not yet supported for UDIMs.

See [[Node Masks]] for more information.

### Layer Channels
This lists the channels that the layer contains.

The checkbox to the left of the channel name enables/disables a channel. When 
disabled the layer behaves as if it doesn't have that channel and is ignored 
when the layer stack calculates the channel's final value.

To the right of the channel name the [[Blend Mode | Blend Modes]] of the channel
can be selected. If the value is *Custom* then a node group to use for blending can
be set in the [[Custom Blend Mode](#custom-blend-Mode) section below. 
If the value is *Default* then the value set for this channel in the 
[[Layer Stack Channels Panel]] is used.

**[+]** - Adds a channel to the current layer. Displays a menu with a selection of 
channels that can be added. Only channels currently enabled on the layer stack 
are shown. 

**[-]** - Removes the selected channel from the layer.

### Custom Blend Mode
This section appears when the selected channel has *Custom* as it's blend mode.
The drop-down menu displays all node groups that can be used as a blending operation
as well as the option to create a new node group with a default setup for a blend mode.

See [[Blending]] for more information.

**Edit** - Opens the node group in an available Shader Editor

**Rename** - Renames the node group.

### Hardness
Sets the [[Hardness]] of the selected channel for this layer. 
The hardness controls how smoothly the channel transitions between values. 
If the value is *Custom* then a node group can be selected as this channel's hardness
function. If the value is *Default* then the value set for this channel in the 
[[Layer Stack Channels Panel]] is used.

The button next to the hardness selection copies the selected hardness value
(including threshold/custom groups) to all of this layer's other channels.

**Threshold** - Some hardness functions support a threshold value which determines
the middle of the hardness function. E.g. For *Binary* a value of 0.25 will cause 
alpha values less than 25% to become 0 and values above 25% to become 1.

### Channel Socket
This provides a quick way to edit the value of the selected channel in the node 
tree of this layer's material.
<img align="right"
src="https://user-images.githubusercontent.com/111190478/193379745-ce3cb923-21c3-4f7e-9585-1b22d3c6340d.jpg"
alt="The Layer Stack Channels Panel"
/>

### Channel List
This is a list of all the channels on the layer stack. Initially the layer
stack has a channel for each socket on the node it was initialized against,
but channels can be added or removed at any time.

Channels can be enabled/disabled using the checkbox next to the channel's name.
Only enabled channels can be added to layers and appear as sockets on the 
*Material Layers* node.

**Sort By Enabled** - Causes enabled layers to appear at the top of the channel
list.

**[+]** - Adds a new channel to the layer stack and enables it. Note that channel
names are case-sensitive.

**[-]** - Removes the selected channel from the layer stack.

**Type** - The type of the selected channel. Can be one of these values:
- **Float** - Scalar float in [-inf, inf].
- **Float Factor** - Scalar float in [0, 1].
- **Color** - RGB color.
- **Vector** - 3D vector.

Currently it is not possible to change the type of a channel, but the channel can
be removed and re-added with a new type.

### Default Blend Mode
The default blend mode for the selected channel. This is the blend mode used by layer
channels of the same type when their blend mode is set to *Default*.

When set to *Custom* the specified node group is also used by layer channels.

See also [[Blending]].
 
### Default Hardness
The default hardness for the selected channel. Like the default blend mode this is the 
hardness function used by layer channels of the same type when their hardness is set to
*Default*.

When the selected hardness has a threshold value or is set to *Custom* these are also used
by layer channels.

The button next to the hardness selection copies the selected hardness value 
(including threshold/custom group) to all of the other channels in the channel list.

See also [[Hardness]].
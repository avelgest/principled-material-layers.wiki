Blending determines how a layer's channels interact with the channels of the layer below. 
Each of a layer's channels has its own blending mode.

All of the values of the MixRGB shader node are supported and the *Custom* option allows
for any compatible node group to be used as a blending operation.

<img align="right"
src="https://user-images.githubusercontent.com/111190478/193396316-42c0c6a8-3b28-4dbc-beb1-e9456ce423b0.jpg"
alt="Custom Blend Group"
/>


Node groups used as a custom blending operation (example right) should have inputs 
and outputs like the MixRGB node (i.e. one scalar input followed by two color inputs
and one color output). The first input is the layer's alpha, the second is the 
channel's value from the previous layer whilst the third is the channels value from
this layer's material.

The blend mode of a layer's channel may be set in the channel list of the
[[Active Layer Panel]]. When the blend mode is *Custom* the node group to use can 
be set below the channel list when the channel is selected.

When a channel's blend mode is set to *Default* the value for that
channel set in the 
[[Layer Stack Channels | layer-stack-channels-panel#default-blend-mode]] panel is used. 
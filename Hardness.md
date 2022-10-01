![hardness_cmp](https://user-images.githubusercontent.com/111190478/193186614-12ac7eed-df12-4ea4-a32a-64486863a208.jpg)
*Hardness modes on all channels (left to right): Linear, Smootherstep x3, Binary*

Hardness controls how smoothly the channel transitions between values. For example *Metallic*
is often limited to being either 0 or 1, but layers frequently have alpha values between
those values. The *Binary* hardness option can fix this by treating all low alpha values as 0 and
all high values as 1. Which values are high or low depends on the hardness threshold value which 
can be set for certain hardness options.

Currently only the *Binary* hardness mode supports a threshold value.

The current hardness modes are:
- **Linear** - Channel transitions normally as if no hardness function were applied.
- **Binary** - Channel instantly transitions (at threshold value) between 0% and 100%.
- **Smoothstep** - Channel transitions using a smoothstep function.
- **Smootherstep** - Channel transitions using a smootherstep function (sharper than Smoothstep).
- **Smootherstep x2** - Channel transitions using a chain of two smootherstep functions
(sharper than Smootherstep).
- **Smootherstep x3** - Channel transitions using a chain of three smootherstep functions
(sharper than Smootherstep x2).
- **Custom** - Uses a node group as a hardness function. The node group should take one or
two scalar inputs (the first is the input alpha, the second is the threshold) and output a
single scalar value.

The hardness of a layer's channel may be set in the 
[[Active Layer Panel | active-layer-panel#hardness]] when the layer is selected. 
When a channel's hardness is set to *Default* the value for that
channel set in the [[Layer Stack Channels | layer-stack-channels-panel#default-hardness]]
panel is used. 
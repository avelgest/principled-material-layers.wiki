
![node_mask2](https://user-images.githubusercontent.com/111190478/193393609-01fc553b-bf11-4ceb-8e3d-a5d3a36b4b11.jpg)<br>
*Example of a basic node mask on a rust layer*

Each layer may optionally have a node mask. This is a node group with a single
scalar output which is multiplied with the layer’s opacity and painted alpha
value to calculate the layer’s final alpha value. 

The node mask can be edited by pressing the node button next to the node mask
selection in the [[Active Layer panel]], which opens the node mask as a group
in any available Shader Editor.

All layers except the base layer may have a node mask.<br>
Multiple layers may use the same node group as a node mask.

Note that node masks do not prevent areas of the mesh from being painted on: 
they only multiply the painted alpha in the layer stack's node tree.

A node mask may be added in the [[Active Layer panel | active-layer-panel#node-mask]].

### Apply Node Mask
<img align="right"
src="https://user-images.githubusercontent.com/111190478/193393798-aff179e9-591f-4cb3-b915-d94872649b3c.jpg"
alt="Apply Node Mask pop-up"
/>
Applying the node mask permanently multiplies the layer's painted alpha by the node mask.
Fill layers are automatically converted into paint layers when the node mask is applied.
Layer stacks using tiled images do currently support *Apply Node Mask*.

**Samples** - The process of applying the node mask involves baking it to an image. This is
the number of Cycles samples used when baking. Increasing the number of samples slightly 
increases the quality, but means a longer baking time.

**Keep Node Mask** - After the node mask is applied keep using the same node group as this
layer's node mask. If this is unchecked the layer will have no node mask after it has been
applied.
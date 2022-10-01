<img align="right"
src="https://user-images.githubusercontent.com/111190478/193386339-b5d8b26d-5d7d-4604-bc6b-77ad54ac9aa6.jpg"
alt="Replacing a layer's material from the asset browser"
/>

**UV Map** - The UV map used for mapping the object onto bake and paint layer images.

**Auto-Connect New Sockets** - Whenever a socket is added to a *Material Layers* node
(e.g. when a socket is enabled in the [[Layer Stack Channels Panel]]) the new socket
will be automatically connected to a matching socket on the shader node if the socket
is not already connected. 

**Layer Size** - The size of the images used for paint layers.

**Resize Layers** - Resizes the images used for paint layers (not available for tiled
images).

**Use Tiled Storage** - Only needed if shader compilation fails due to exceeding the shader
image unit limit. Copies the images used by the add-on to a tiled image to bypass the image 
limit. Significantly increases memory usage.

**Never Bake to sRGB** - Only used when *Use Tiled Storage* is checked. Always bake images as 
non-color data. Reduces the number of shader image units used.

### Bake Settings
These settings are used by *Bake Layers* and *Bake Layers Below*.<br>
*Bake Layer Stack* is unaffected by these settings.

**Bake Size** - The size (percentage of *Layer Size*) of images to use for baking. Smaller 
images increase the speed of the bake, but are lower quality. 

**Bake Samples** - The number of Cycles samples to use for baking. Higher values
slightly improve the quality, but baking takes longer.

**Always Bake as Float** - Bake all channels to floating point images. Potentially better
quality, but images need much more memory.

**Shared Bake Images** - If checked, up to 3 scalar channels may be packed in to the RGB 
channels of a single image.

**Skip Simple** - If checked, channels with simple values that are relatively easy to 
compute are skipped when baking.
### How can I get this plugin?
This plugin is available on the Unreal Engine Marketplace.
[https://www.unrealengine.com/marketplace/en-US/product/get-relief-rcsm-generator](https://www.unrealengine.com/marketplace/en-US/product/get-relief-rcsm-generator)

### Is this code plugin per user?
This plugin requires one active member of a project to have a valid purchased license through the Unreal Engine Marketplace. Additional licensing options are available by contacting the developer directly at support[at]dowlingsoka.com

### Does this tool work with my texture provider? (ie. Megascans/Textures.com/AmbientCG/SubstanceSource)
Yes! All that is required is a valid heightmap and other textures to deform. You will be responsible for incorporating the material functions into your own base materials regardless of which texture tool you use.

Note: This tool assumes a white (value of 1) pixel is the surface of the texture and a black (value of 0) texture is the deepest point of the relief. Therefor you may need to do additional adjustments to the height/displacement maps to get good results from your heightmaps. Basic adjustments (white point, black point, ceiling, floor, and bias can be done directly in the tool. Currently the tool does not support inverting the heightmap.

### I've tried using the material functions to make decals with parallax, but I get incorrect results whenever the decal is rotated, what do I do?
Make sure you are using the MF_ReliefMapping_Decal_POM or _RCSM material functions and not the MF_ReliefMapping_POM / _RCSM functions. Decals require the camera vector be modified based on the decal rotation to work appropriately.

### Things aren't working! What do I do?
You can contact support[at]dowlingsoka.com with specific issues to get support for issues not covered in this document.
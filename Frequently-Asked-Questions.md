### How can I get this plugin?
This plugin is available on the Unreal Engine Marketplace.
[https://www.unrealengine.com/marketplace/en-US/product/get-relief-rcsm-generator](https://www.unrealengine.com/marketplace/en-US/product/get-relief-rcsm-generator)

***

### Is this code plugin per user?
This plugin requires one active member of a project to have a valid purchased license through the Unreal Engine Marketplace. Additional licensing options are available by contacting the developer directly at support[at]dowlingsoka.com

***

### Does this tool work with my texture provider? (ie. Megascans/Textures.com/AmbientCG/SubstanceSource)
Yes! All that is required is a valid heightmap and other textures to deform. You will be responsible for incorporating the material functions into your own base materials regardless of which texture tool you use.

Note: This tool assumes a white (value of 1) pixel is the surface of the texture and a black (value of 0) texture is the deepest point of the relief. Therefor you may need to do additional adjustments to the height/displacement maps to get good results from your heightmaps. Basic adjustments (white point, black point, ceiling, floor, and bias can be done directly in the tool. Currently the tool does not support inverting the heightmap.

***

### I've tried using the material functions to make decals with parallax, but I get incorrect results whenever the decal is rotated, what do I do?
Make sure you are using the MF_ReliefMapping_Decal_POM or _RCSM material functions and not the MF_ReliefMapping_POM / _RCSM functions. Decals require the camera vector be modified based on the decal rotation to work appropriately.

***

### Can I use vertex painting (or texture masks) to blend different materials with this in and out?

Kinda, but not perfectly. Height Blending two relief mapped textures together is possible but expensive, you end up raymarching both relief textures instead of just one. RCSM still benefits for this over other techniques like POM because you can use the space-leaping algorithm still relatively effectively. This works great for uniform heights, but less so with varying heights. It is still possible but performance will suffer.

As such, I have not implemented the dual raymarched loop necessary to do so effectively.

Naïve blending of one or more RCSM material and another will result in one of the layers 'floating' and can cause undesirable artifacts up close. How important this is up to you. If you wish to lessen these artifacts you can 'blend' away the RCSM effect using the vertex color before starting your height-blend. This will flatten the parallax effect as you approach a blend region but will minimize artifacts.

***

### Can I use this plugin with Runtime Virtual Textures?
No. Well, kinda.

My recommendation is to use RCSMs for one tiling layer of detail in your landscape, output the landscape attributes (without RCSM) into the RVT output, and then when close blend to the full cost material based on a distance mask.

#### But I don't want to do that... Is there any other way?

Runtime Virtual Textures occasionally take 'snapshots' from an orthographic top-down perspective of different texture tiles of an area. These aren't updated every frame, and in most cases are used to dramatically reduce the cost of the landscape by presenting these snapshots instead of the full material.

Running RCSMs or POM into the Runtime Virtual Texture Output is meaningless, and just a waste of performance, so don't do that.

It is **theoretically** possible to sample the runtime virtual texture's resultant height (assuming you output texture height and not world height) to sample the runtime virtual texture multiple times in the POM loop to get some depth back to the results. But this has a lot of potential problems and setbacks, and won't be cheap, and you'll have to implement the custom node logic yourself.

RCSMs are completely non-viable in this scenario.

Even trying to output an absurdly large 32k Virtual Texture Streaming texture or something for a small landscape and generate an RCSM off of that is non-viable as well since generating an RCSM nearly big enough to hold up would take too long (and likely crash your GPU) so only POM is available even for the experiments.

***

### Can I use this plugin with Virtual Texture Streaming?
Yes! You may need to convert/update the example materials if you are using those, but everything is compatible with Virtual Texture Streaming. (The RCSM texture can not use virtual texture streaming, but the other textures can.)

***

### My textures use virtual texture streaming, but are all blurry, and there are lots of warnings in the material.
The material you use must use the correct type (and its default textures must be correct). This means mixing and matching with Virtual Texture streaming is difficult. You can circumvent some issues by using explicit derivatives, but generally it is best to have a Virtual Texture and non-Virtual Texture version of each base material. 

You can convert the existing Megascans Example Material to support Virtual Texture Streaming by converting the textures in `/ReliefMapping/MaterialLibrary/DefaultTexture` to virtual textures, but you must also replace the default RCSM texture with a non-VT black version.

***

### At higher resolutions my editor is crashing, how do I fix this?
You likely have a less powerful GPU, but even the latest and greatest can struggle with the larger texture sizes. The system attempts to throttle how many pixels are processed, but this hasn't been thoroughly tested on weaker hardware.

Under the advanced tab there is an **Iteration Bucket Size** parameter, this can be used to limit how many pixels are visited each frame. Hopefully lowering this number will prevent your GPU hang.

![image](https://user-images.githubusercontent.com/3629598/194797293-b45d3241-58b2-480d-87ae-484ffcf2a06a.png)

I recommend doing a binary search by halving the value until it stops crashing and incrementally increasing the bucket size to get the highest number that doesn't crash.

***

### Does this plugin support shadows?

Like all relief mapping systems, (without substantial changes and extensive cost) cascaded, raytraced, or virtual shadows are not supported. Cone-step shadows *can* be implemented directly in the shader, but due to their many limitations I have not implemented them in my material functions. This is mostly because they are limited to a fixed number of lights, have no way to prevent over/double shadowing, and are generally flawed.

*Contact Shadows* are supported from all light types since the depth buffer can be modified. Contact shadows have their own limitations but are fully functional in the engine and are my recommended method for handling shadows with this system.

Remember to turn off **Dynamic** and **Raytraced** shadows when using the pixel depth offset feature. Also remember to turn off **Affects Distance Field Lighting**

***

### My meshes are turning black.

You likely are using the *Pixel Depth Offset* output and dynamic shadowing. This is causing the mesh to intersect its own shadowing. Turn off any non-contact shadows on meshes using the pixel depth offset output in their materials.

***

### What about UE4.XX support?

I have no intention of back-porting to earlier unreal versions. This is because backwards porting content assets is time-consuming and functionally requires fully rebuilding those assets. It also increases the burden on me to add new features, since those new features need to work in both versions. You are free to try to do the backport by yourself if you are interested, but it won't be trivial so I don't recommend it.


***

### Things aren't working! What do I do?
You can contact support[at]dowlingsoka.com with specific issues to get support for issues not covered in this document.
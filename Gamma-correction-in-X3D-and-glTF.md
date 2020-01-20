* [What is gamma correction](#what-is-gamma-correction)
   * [Pseudo-code](#pseudo-code)
* [X3D](#x3d)
* [X3DOM](#x3dom)
* [CGE](#cge)
* [glTF](#gltf)
   * [glTF specification prose, 1](#gltf-specification-prose-1)
   * [glTF sample implementation closer look](#gltf-sample-implementation-closer-look)
   * [glTF specification prose, 2](#gltf-specification-prose-2)
   * [glTF specification prose, 3](#gltf-specification-prose-3)
* [Summary](#summary)


# What is gamma correction

Nice summary:

https://blog.molecular-matters.com/2011/11/21/gamma-correct-rendering/

Short version: To be correct (this is called "linear workflow"):

1. you should do "pow(x, 2.2)" when reading colors from inputs (textures, explicit vector parameters like `Material.diffuseColor`)
2. you should do "pow(x, 1 / 2.2)" as last step before storing pixel color in color buffer

AD 1 - Note that it can be avoided (for textures and/or explicit parameters) if you know that they are already provided in proper space for "linear workflow" (i.e. they represent real physical values, not caring how would they display on typical monitor). 

AD 1 - Of course this operation only applies to RGB components of colors (because they are physically-incorrect in most images, to display properly on typical monitors). Alpha is untouched.

AD 1 and 2 - There are OpenGL extensions to avoid doing these operations (texture formats, FBO formats), by declaring texture/buffer format as SRGB. See https://en.wikipedia.org/wiki/SRGB for links to OpenGL extensions.

More info:

* https://en.wikipedia.org/wiki/SRGB
* https://www.vfxwizard.com/tutorials/gamma-correction-for-linear-workflow.html
* https://gamedevelopment.tutsplus.com/articles/gamma-correction-and-why-it-matters--gamedev-14466

Note that tone mapping is often related, but it has a different purpose: "gamma correction" is about making lighting calculations correct, while "tone mapping" is about enhancing the result in a visually-pleasing way. See https://en.wikipedia.org/wiki/Tone_mapping .

## Pseudo-code

This is lighting calculation (Phong lighting model) without gamma correction:

```c
main()
{
  md = Material.diffuseColor * texture2D(Material.diffuseTexture);
  ms = Material.specularColor * texture2D(Material.specularTexture); // specularTexture is new in X3Dv4
  me = Material.emissiveColor * texture2D(Material.emissiveTexture); // emissiveTexture is new in X3Dv4
  result = me;
  for i = 0 to lights.count - 1 do 
  {
    result += md * lights[i].color * diffuseFunction(normal, point - light[i].position);
    result += ms * lights[i].color * specularFunction(normal, point - light[i].position, point - camera);
  }
  gl_FragColor = result;
}
```

Below is lighting calculation (Phong lighting model) with gamma correction, assuming that both material parameters and textures need the sRGB transfer (`pow(x,2.2)`) applied. As far as I understand, this is what X3DOM does for gamma="linear". As you can see, the modifications boil down to adding appropriate `pow` calls at the very beginning and very end of the calculations.

```c
main()
{
  md = pow(Material.diffuseColor * texture2D(Material.diffuseTexture), 2.2);
  ms = pow(Material.specularColor * texture2D(Material.specularTexture), 2.2);
  me = pow(Material.emissiveColor * texture2D(Material.emissiveTexture), 2.2);
  result = me;
  for i = 0 to lights.count - 1 do 
  {
    result += md * lights[i].color * diffuseFunction(normal, point - light[i].position);
    result += ms * lights[i].color * specularFunction(normal, point - light[i].position, point - camera);
  }
  gl_FragColor = pow(result, 1 / 2.2);
}
```

# X3D

X3D spec doesn't say anything about whether you should do gamma-correction (TODO grep for sRGB, gamma, linear), as far as I know.

# X3DOM

https://doc.x3dom.org/tutorials/lighting/gamma/index.html

Important: _All textures and RGB colors are assumed to be gamma coded (the norm for 99.9% of image material)_. As I understand: This means that in case of `Environment.gammaCorrectionDefault="linear"`, they do "pow(x, 2.2)" on all inputs:
- including colors sampled from textures, 
- including colors from `Material.diffuseColor` etc.

# CGE

For now we don't do anything about gamma correction. So we're like X3DOM with `Environment.gammaCorrectionDefault="none"`.

TODO: I will definitely want to implement `Environment.gammaCorrectionDefault` following X3DOM. 
- Not yet decided at which CGE version (probably not 7.0), 
- or at which version the gamma-corrected calculations will be default (in the future, they should be default).

# glTF

## glTF specification prose, 1

glTF specification says:

https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#materials

* _"RGB color values use sRGB color primaries."_ 

    What does it mean? Investigating glTF sample implementation, stuff like `baseColorFactor` is assumed to be already provided in linear space (not  sRGB).

* Textures should use sRGB transfer function:

    - _"The baseColorTexture uses the sRGB transfer function and must be converted to linear space before it is used for any computations."_
    - emissiveTexture: _"This texture contains RGB components encoded with the sRGB transfer function."_

    Investigating glTF sample implementation, they do `SRGBtoLINEAR` (which does `pow(x,2.2)` basically) on all colors sampled from color textures (like `baseColorTexture`).

I think above means: _you should use gamma correction, assuming textures are in sRGB_. 

- this is consistent with X3DOM "linear" approach for textures
- this is not consistent with X3DOM "linear" approach for parameters like `Material.diffuseColor`

## glTF sample implementation closer look

sRGB is practically "power 2.2", see https://blog.molecular-matters.com/2011/11/21/gamma-correct-rendering/

glTF sample implementation: https://github.com/KhronosGroup/glTF-Sample-Viewer/

sRGB conversion functions are in tone mapping GLSL code: https://github.com/KhronosGroup/glTF-Sample-Viewer/blob/master/src/shaders/tonemapping.glsl

Shader code, when accessing texture, does SRGBtoLINEAR, like `SRGBtoLINEAR(texture2D(u_BaseColorSampler, getBaseColorUV()))` (hint: grep glTF-Sample-Viewer code for SRGBtoLINEAR).

See e.g. https://github.com/KhronosGroup/glTF-Sample-Viewer/blob/master/src/shaders/metallic-roughness.frag

```
#ifdef HAS_BASE_COLOR_MAP
    baseColor = SRGBtoLINEAR(texture2D(u_BaseColorSampler, getBaseColorUV())) * u_BaseColorFactor;
#else
    baseColor = u_BaseColorFactor;
#endif
```

And SRGBtoLINEAR in practice just does "pow(x, 2.2)".

Observe: glTF does *not* adjust `baseColorFactor`. It assumes that it's already in "linear" space.

At the end (right at wring `gl_FragColor.rgb` they convert color using `LINEARtoSRGB`. Possibly using tone-mapping function `toneMap`, all tone-mapping in practice also call `LINEARtoSRGB` at end.

```
#ifndef DEBUG_OUTPUT // no debug

   // regular shading
    gl_FragColor = vec4(toneMap(color), baseColor.a);

#else // debug output

// ... skipped various debug features

    #ifdef DEBUG_BASECOLOR
        gl_FragColor.rgb = LINEARtoSRGB(baseColor.rgb);
    #endif

// ... skipped various debug features

    gl_FragColor.a = 1.0;

#endif // !DEBUG_OUTPUT
```

## glTF specification prose, 2

glTF also says:

_Implementation Note: Color primaries define the interpretation of each color channel of the color model, particularly with respect to the RGB color model. In the context of a typical display, color primaries describe the color of the red, green and blue phosphors or filters. The same primaries are also defined in Recommendation ITU-R BT.709. Since the overwhelming majority of currently used consumer displays are using the same primaries as default, client implementations usually do not need to convert color values. Future specification versions or extensions may allow other color primaries (such as P3) or even provide a way of embedding custom color profiles._

I think the above paragraph just means "most existing dislays use CRT". It doesn't really say whether the renderer should or not should not do gamma correction.

So, as far as I understand, the above paragraph doesn't say anything particularly interesting for us.

## glTF specification prose, 3

glTF does not say explicitly "you must do linear workflow". It simply says stuff like "this texture should use sRGB transfer" which means that, to have correct results, you should do linear workflow.

https://github.com/KhronosGroup/glTF/tree/master/specification/2.0

It seems their lighting spec doesn't explicitly say to use "linear workflow" (i.e. convert colors), looking at
- https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#appendix-b-brdf-implementation or
- https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Vendor/EXT_lights_image_based
- https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Khronos/KHR_lights_punctual


# Summary

- treatment of textures **matches** between "glTF sample implementation" and "X3DOM with `Environment.gammaCorrectionDefault=linear`. They both apply `pow(x,2.2)` to it.

- treatment of explicit parameters (like `diffuseColor` in X3D, `baseColorFactor` in glTF) **differs** between "glTF sample implementation" and "X3DOM with `Environment.gammaCorrectionDefault=linear`. X3DOM will do `pow(x,2.2)` on them, glTF will not.

What to do in X3Dv4?

- textures should definitely be assumed in sRGB
- undecided about material parameters. 

    X3DOM approach is simpler: just do `pow(x,2.2)` on all inputs. 

    But it means that glTF -> X3D converter should change `baseColor` vector to apply `pow(x,1/2.2)` (only to later do `pow(x,2.2)` when reading it for rendering).
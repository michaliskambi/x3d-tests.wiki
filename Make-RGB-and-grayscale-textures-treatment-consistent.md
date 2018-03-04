The goal is to change the specification such that "grayscale texture" is for X3D material mixing (aka "light calculation") used the same way as "RGB texture with red=blue=green on all pixels".

Current X3D specification rule is more complicated, saying to use "modulate mode" for grayscale textures, but "replace mode" for RGB textures. See https://castle-engine.io/x3d_multi_texturing.php#section_default_texture_mode . This rule is:

* Surprising for X3D authors. No other graphical system (e.g. default Unity3d shaders) makes by default such distinction between grayscale and RGB textures. Everyone else (by default) just always modulates, i.e. texture color is multiplied by material color, and it does not matter if texture image is RGB or grayscale.

* Limiting for X3D authors. Approach to "modulate always" is more flexible, and does not cost _anything_ on existing GPUs.

* It is uneasy to implement. Some image loaders do not expose the necessary information about the image header. Detecting the grayscale/RGB based on image contents (like Castle Game Engine and FreeWRL does) is done instead. But it would be dangerous if the existence of such detection changes the behavior of the texture, and the texture author has no way to "force the texture to be treated as RGB" while keeping all pixels with equal red = green = blue components. After my proposed change, the existence of such detection would be merely an optimization -- something that X3D browsers can certainly do, to optimize GPU memory usage, but it does not change the correctness of the output.

* It is already inconsistently applied in current X3D implementations. See my tests on https://castle-engine.io/x3d_multi_texturing.php -- the relevant test is _9. material_color_mixed_with_texture_color_ on that page.

My implementation (Castle Game Engine) does it against the current specification, by default we just always multiply `texture.rgb * material.rgb`, regardless if the texture is RGB or grayscale. This is the one place where I
knowingly, deliberately implemented something differently than what X3D specification says --- because the specification behavior is really uncomfortable in my eyes, for X3D authors too. 

It seems that a simple change to the specification (treat grayscale textures same as RGB) would make things easier both for developers and for X3D authors.

We have discussed this on x3d-public already: http://web3d.org/pipermail/x3d-public_web3d.org/2017-April/006347.html

The proposed course of action is to make this change dependent on declared X3D version, i.e.

```
if X3D.major_version >= 4 then
  result := material.rgb * texture.rgb
else
  result := <do whatever you were doing previously, to not surprise your own users>;
```

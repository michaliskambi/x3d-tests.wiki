# What is this?

This document reflects my (Michalis) experience of implementing glTF in [Castle Game Engine](https://castle-engine.io/). We load glTF files in _Castle Game Engine_, and convert them internally to [X3D nodes](https://castle-engine.io/vrml_x3d.php) before doing anything substantial (like rendering or animating). So I needed to express _every_ idea from glTF (that I want to support in CGE) as _some_ X3D node/field construction.

And I wanted to have lots of glTF features: [Physically-Based Rendering, animations (skinned and not skinned), lights, cameras etc.](https://castle-engine.io/creating_data_model_formats.php#section_gltf).

The unit that implements the conversion is here: [X3DLoadInternalGltf source code](https://github.com/castle-engine/castle-engine/blob/master/src/x3d/x3dloadinternalgltf.pas). If anything in this is not clear, just go there and read the actual source.

I welcome feedback from other browsers about how they implement glTF. I have collected some information in [[Binary meshes]] about some X3DOM parts. You can write e.g. on [x3d-public mailing list](http://web3d.org/mailman/listinfo/x3d-public_web3d.org) and I will try to incorporate it here.

# Who is this document for?

1. For people using glTF in conjunction with X3D. It may be helpful to you to know what happens under the hood when you do `Inline { url "model.gltf" }` in X3D. 

    E.g. it is useful to know that each glTF animation is a `TimeSensor` in X3D, and you can control it from X3D. We demonstrate this case in [skinned_anim_run_animations_from_x3d.x3dv](https://github.com/castle-engine/demo-models/blob/master/blender/skinned_animation/skinned_anim_run_animations_from_x3d.x3dv) (to test it, download [demo models](https://github.com/castle-engine/demo-models/) and open  `blender/skinned_animation/skinned_anim_run_animations_from_x3d.x3dv` with [view3dscene](https://castle-engine.io/view3dscene.php).

2. For browser implementors that already support X3D, and want to add glTF. This means you probably want to implement something similar to what I'm doing.

<!-- # Sample input (glTF) and output (X3D)
TODO
-->

# Materials

- **The standard [glTF pbrMetallicRoughness material](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#materials)** should be converted to X3D 4.0 `PhysicalMaterial` node. The names and interpretation of the fields `base*`, `emissive*`, `metallicRoughness*`, `normalTexture` is deliberately consistent between `PhysicalMaterial` and glTF standard material, to make this a straightforward conversion. All texture data is treated the same way.

- **glTF materials specified with [KHR_materials_unlit](https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Khronos/KHR_materials_unlit) extension** should be converted to X3D 4.0 `UnlitMaterial`. Note that `baseColor/baseTexture` are converted to X3D `emissiveColor/emissiveTexture` (we are inconsistent in naming here with glTF (base->emissive), because this is better: this color is really used like "emissive" and it allows for `X3DOneSidedMaterialNode` to have `emissive*` fields that are inherited by all materials).

- **glTF materials specified with [KHR_materials_pbrSpecularGlossiness](https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Khronos/KHR_materials_pbrSpecularGlossiness) extension** *cannot* for now be reliably converted to a standard X3D node. This is a possible candidate for future X3D versions. For now, you can handle them by converting to _pbrMetallicRoughness_ coefficients, but this is far from perfect. My [X3DLoadInternalGltf source code](https://github.com/castle-engine/castle-engine/blob/master/src/x3d/x3dloadinternalgltf.pas) has some code to convert them, but only on CPU at loading (so textures with SpecularGlossiness coefficients are ignored, which breaks the look of some models).

    X3DOM has a little different variant of `PhysicalMaterial` that seems to account for specular/glossiness, judging from field names in the example on [[Binary meshes]].

# Gamma Correction

While _gamma correction_ is not something to take into account at _conversion_ moment (you don't need to convert nodes/colors differently), it's something to take into account when rendering.

Gamma correction is necessary to get the same rendering results as glTF. X3D does not specify whether to do gamma correction. 

* Analysis what various implementations/specs do about gamma correction: https://github.com/michaliskambi/x3d-tests/wiki/Gamma-correction-in-X3D-and-glTF
* Documentation of gamma correction in Castle Game Engine: https://castle-engine.io/manual_gamma_correction.php

CGE does gamma correction by default only on PBR materials. This allows to get good look for PBR materials from glTF, but also keep backward-compatible look for Phong and unlit. To be precise:
- by default gamma correction is enabled for `PhysicalMaterial` (regardless if it comes from glTF or explicit X3D), 
- by default it is disabled for `Material` and `UnlitMaterial` (again, regardless if it comes from glTF or explicit X3D).

This is not perfect (for 100% glTF compatibility one should enable it *always*, so also on `UnlitMaterial` -- yes it has an effect on how the emissive color field is processed). But this default seems best to do _"what authors expect"_ while simultaneously _"not break a lot of existing models"_ (we use `UnlitMaterial` a lot internally in CGE already, and the Phong `Material` is used in almost all existing VRML/X3D models).

For 100% glTF correctness, you should use gamma on all glTF possible materials (so PBR and unlit). In CGE, user can switch `GammaCorrection := gcAlways` to achieve this.

[X3DOM does gamma correction always, by default](https://doc.x3dom.org/tutorials/lighting/gamma/index.html).

Future X3D specification may address this. 

# alphaMode

glTF allows to specify `alphaMode` which forces the author to explicitly choose alpha treatment: opaque, blend, mask (alpha-test).

This is a great feature IMHO, because auto-detecting this unavoidably fails in some complicated situations. X3D specification doesn't say how to decide whether you use blending or alpha-testing. While some cases are easy to auto-detect (if `Material.transparency` is `0.75` that you probably want blending), other cases are harder (need to analyze the texture contents to differentiate from yes/no alpha channel and smooth alpha channel; and what do you do in case multiple textures (using `MultiTexture` or various texture slots) indicating different blending?).

In _Castle Game Engine_ we have a solution for this [Appearance.alphaChannel](https://castle-engine.io/x3d_implementation_shape_extensions.php#section_ext_alpha_channel). It's generally useful, and it allows to express glTF `alphaMode` in a straightforward fashion. I recommend other browsers to implement it, and hope to introduce it in future X3D versions.

# alphaCutoff

X3DOM [Appearance.alphaClipThreshold](https://doc.x3dom.org/author/Shape/Appearance.html) seems to provide a straightforward translation of this. (TODO: Not tested in X3DOM. Not yet implemented in CGE. Linked X3DOM docs show wrong default, most likely. CGE now does alpha testing with 0.5.)

# Per-vertex colors

glTF mesh can contain a `COLOR_0` attribute. This can be translated to X3D `Color` or `ColorRGBA` node (depending on whether accessor type is vec3 or vec4), with a caveat: the X3D `Color` or `ColorRGBA` nodes replace the color by default, while glTF attributes multiply them.

In _Castle Game Engine_ we introduced `mode` to `X3DColorNode` to address this.

```
SFString  []  mode  "REPLACE"  # allowed values: ["REPLACE","MODULATE"]
```

- "REPLACE" is default, and is compatible with X3D 3.
- "MULTIPLY" means to multiply per-vertex colors (with the same value as was replaced by "REPLACE", like `Material.diffuseColor` or `PhysicalMaterial.baseColor` or `UnlitMaterial.emissiveColor`, with alpha added from `XxxMaterial.transparency`).

So when you import glTF, simply set `mode` to `"MULTIPLY"` on `Color` / `ColorRGBA` node, to get behavior required by glTF.

# Texture coordinates

glTF says that vertical texture coordinates 0..1 go from top to bottom.

X3D, like OpenGL, says that vertical texture coordinates 0..1 go from bottom to top.

There are various possible ways to reconcile this. In _Castle Game Engine_ I introduced [flipVertically](https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_flip_vertically) field for this purpose. It is set to `TRUE` for all texture nodes created when importing glTF. This allows me to forget about this problem later (in shader code), and I don't need to process texture coordinates. I only need to flip image vertically at loading, which can be done in zero time (because many graphic formats, like PNG, actually already store the data from bottom to top).
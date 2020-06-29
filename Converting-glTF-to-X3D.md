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

# alphaMode

glTF allows to specify `alphaMode` 

TODO

 from glTF (although I do have a solution for this in
      CGE, called "Appearance.alphaChannel", see
      https://castle-engine.io/x3d_implementation_shape_extensions.php#section_ext_alpha_channel
      )


# Gamma Correction

To do or not to do [gamma correction](https://github.com/michaliskambi/x3d-tests/wiki/Gamma-correction-in-X3D-and-glTF) ? 

This is not yet decided in X3D 4.0 specification. In [_Castle Game Engine_ I implement gamma correction](https://castle-engine.io/manual_gamma_correction.php) and by default it is enabled for `PhysicalMaterial` (regardless if it comes from glTF or explicit X3D), and disabled for `Material` and `UnlitMaterial` (again, regardless if it comes from glTF or explicit X3D).

This is not perfect (for 100% glTF compatibility one should enable it *always*, so also on `UnlitMaterial` -- yes it has an effect on how the emissive color field is processed). But this default seems best to do _"what authors expect"_ while simultaneously _"not break a lot of existing models"_ (we use `UnlitMaterial` a lot internally in CGE already, and the Phong `Material` is used in almost all existing VRML/X3D models).
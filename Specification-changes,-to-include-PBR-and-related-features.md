This page is the 3rd part (out of 3) of the [[Include PBR (PhysicalMaterial and related concepts) in the official X3D specification]] series. It describes the actual proposed X3D specification changes.

The up-to-date result of this is summarized here: [[X3D version 4: New features of materials, lights and textures]].

**The changes described in this page are grouped in _"waves of changes"_**.

- Each "wave" is something that should be applied completely on the specification, as only when the complete "wave" is applied the specification remains consistent, that is: new features and old features make sense 100% and everything connects with each other.

- "Waves" may also serve as a guideline (as iterations) for implementations. It makes sense to implement 1st wave, test it, then implement 2nd wave, and so on. It's not the only possible approach (you can e.g. implement `PhysicalMaterial` earlier, and enhance Phong `Material` later), so it's just a guideline, not a rule :)

**Credits** go to everyone with whom _Michalis_ was speaking about PBR. In particular, _Andreas Plesch_ contributed to this a lot, many things below are Andreas' propositions or were born in the discussion between Michalis and Andreas on the _x3d-public mailing list_.

**Examples** are in https://github.com/michaliskambi/x3d-tests/tree/master/pbr .

I will try to keep this page concise and precise, to resemble the actual specification text. A more in-depth discussion of alternative ideas, and why the ideas below were chosen, is on a separate page [[How to add PBR to X3D?]].

Table of Contents:

* [1st wave: enhancements to materials and texturing](#1st-wave-enhancements-to-materials-and-texturing)
  * [New abstract node X3DSingleTextureNode](#new-abstract-node-x3dsingletexturenode)
  * [New prose (in the texturing component): Choosing texture coordinates / transformations (how the xxxTextureChannel works)](#todo)
  * [New abstract node X3DOneSidedMaterialNode](#new-abstract-node-x3donesidedmaterialnode)
  * [Enhanced Material node](#enhanced-material-node)
  * [Clarify what happens with Appearance.texture and MultiTextureXxx nodes](#clarify-what-happens-with-appearancetexture-and-multitexturexxx-nodes)
* [2nd wave: Add physical-based rendering (PBR) material](#2nd-wave-add-physical-based-rendering-pbr-material)
  * [New PhysicalMaterial node](#new-physicalmaterial-node)
* [3rd wave: allow 2-sided materials to benefit from previous waves enhancements](#3rd-wave-allow-2-sided-materials-to-benefit-from-previous-waves-enhancements)
  * [New two-sided material](#new-twosidedmaterial)
* [4th wave: environment lights](#4th-wave-environment-lights)

# 1st wave: enhancements to materials and texturing

This enhances "Shape" component ( http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html ) and "Texturing" with new  features. The enhancements bring:

- Normalmaps, as important feature for all material calculation in 20th century (for both PBR and Phong lighting models).
- Phong Material enhancements, that allows to vary all Phong material parameters (diffuse, specular, emissive...) across a surface. (This enhancements makes `CommonSurfaceShader` no longer useful, we effectively take some of [CommonSurfaceShader](https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_common_surface_shader) ideas and add them to the existing `Material`).
- Keep backward-compatibility of course, so old models using existing nodes and materials will keep working as-is, using Phong lighting model. Authors can (but don't have to) gradually use new features, adding new textures to existing materials, and/or converting Phong `Material` to `PhysicalMaterial` (there is no automatic conversion possible, this has to be done by a human, as the results are inevitably different).

## New abstract node X3DSingleTextureNode

An abstract type that intuitively means "any texture except MultiTexture".

Details inside X3Dv4 spec now, in Web3d GitHub repo.

## New prose (in the texturing component): Choosing texture coordinates / transformations (how the `xxxTextureChannel` works)

Details inside X3Dv4 spec now, in Web3d GitHub repo.

Some additional text about them is on https://github.com/michaliskambi/x3d-tests/wiki/How-to-add-PBR-to-X3D%3F#additional-clarifications-what-happens-when-there-are-too-few-entries-for-multitexturecoordinatetransform .

*Historic Note:* Earlier Michalis and Andreas were considering a different approach, where we would add "channel" field to [X3DTextureCoordinateNode](http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html#X3DTextureCoordinateNode) and [X3DTextureTransformNode](http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html#X3DTextureTransformNode) . After a lot of thinking (see here for a long list of arguments: https://github.com/michaliskambi/x3d-tests/wiki/How-to-add-PBR-to-X3D%3F#textures-in-materials-require-access-to-possibly-multiple-texture-coordinates-on-a-mesh-do-we-use-multitexturecoordinate-for-it-or-something-else ) I decided to not do this, for now.

## New abstract node X3DOneSidedMaterialNode

TODO: fix these words, and add to spec what remains:

<p>Authors should provide `normalTexture` alpha channel as opaque 
(for max cross-browser compatibility), unless author wishes to 
use some browser-specific extension. The X3D specification doesn't yet
make use of this channel. 

That is, the texture file should either have no alpha channel, 
and have it filled with value = 1.0. Browsers shall either ignore this alpha channel, 
or use it for browser-specific enhancements.

The `normalTextureChannel` specifies which texture coordinates are to be used by this texture. See the description of "Choosing a texture coordinate channel" in the section above about `xxxTextureChannel` fields.

*Possible room for implementation-specific extensions*: Some browsers may allow special enhancements here:

- CGE allows to use `normalTexture` alpha for a height map, and will adds `SFFloat heightScale` (for now it's in `Appearance.heightMapScale`, see https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_bump_mapping ), to perform parallax bump mapping.

- X3DOM can add here `displacementTexture` and friends (`displacementXxx`) to this abstract node, see https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_bump_mapping 

- Generally, stuff that isn't related to lighting model (Phong or PBR) goes here.

--- 

not necessary to add to spec:

Note: `emissiveColor` and `emissiveTexture` defined this way are 
1. backward-compatible with existing X3D 3, that has `emissiveColor` (default zero) in `Material`
2. trivially compatible with glTF 2.0, that has `emissiveFactor` (default zero) and `emissiveTexture`.

## Enhanced Material node

This is now moved to PR on https://github.com/Web3DConsortium/X3D/pull/8

Comments left from it:

* Note: The `diffuseTexture` is actually `diffuseAlphaTexture`, CommonSurfaceShader even has a name `multiDiffuseAlphaTexture` for it. But calling it as such seems to be more confusing than helpful.

* This is consistent with glTF that says it's `baseColorTexture` alpha is just used for the final alpha used for rendering. `PhysicalMaterial.baseTexture` will be consistent with `Material.diffuseTexture` in this regard.

## Clarify what happens with Appearance.texture and MultiTextureXxx nodes

This is now moved to PR on https://github.com/Web3DConsortium/X3D/pull/8

# 2nd wave: Add physical-based rendering (PBR) material

This adds a new feature (to "Shape" component):

- PBR (physical-based rendering) in a way that is constent to the existing Phong lighting model, and that allows to convert glTF materials to X3D in straightforward fashion.

## New PhysicalMaterial node

This is now moved to PR on https://github.com/Web3DConsortium/X3D/pull/8

glTF says: """In addition to the material properties, if a primitive specifies a vertex color using the attribute semantic property COLOR_0, then this value acts as an additional linear multiplier to baseColor.""" This is not consistent with our Color nodes, that replace.

TODO: Define exact equations for lighting using the above terms. The equations for lighting (I see that they are non-normative in glTF) are in https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#appendix-b-brdf-implementation .

Note: this node, deliberately, uses the same terms with the same interpretation as [glTF 2.0 material](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#metallic-roughness-material). Converting glTF 2.0 material with model "pbrMetallicRoughness" to the X3D node `PhysicalMaterial` is a straightforward copy of the relevant fields.

Implementation notes: See X3DOM implementation, the shader (GLSL) code in
* https://github.com/x3dom/x3dom/blob/webVR/src/shader/ShaderPBRMaterial.js (but this one just calculates diffuse from `baseColor`)
* Search https://github.com/x3dom/x3dom/blob/webVR/src/shader/ShaderDynamic.js for `properties.PBR_MATERIAL`, this applies metallic, roughness.

TODO: Check how X3DOM matches the glTF-suggested lighting equations to calculate BRDF ( https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#appendix-b-brdf-implementation ).

# 3rd wave: allow 2-sided materials to benefit from previous waves enhancements

## New two-sided material

Details inside X3Dv4 spec now, in Web3d GitHub repo. Maybe `TwoSidedAnyMaterial`, maybe just `SFBool twoSided`.

# 4th wave: environment lights

This adds a new light source type (extending the "Lighting" component http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting.html#DirectionalLight ), that uses a cubemap to define environment light (using `X3DEnvironmentTextureNode` defined by the "Cube map environmental texturing" component).

```
EnvironmentLight : X3DChildNode {

  # New fields
  SFNode [in,out] image # Allowed values: X3DEnvironmentTextureNode

  # TODO: the rest
}
```

TODO: Add the rest of necessary fields from https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Vendor/EXT_lights_image_based

TODO: Maybe it can derive from X3DLightNode, and reuse it's `color`, `on` and so on? We definitely want at least an `on` field here, for consistency with existing X3D light sources.

The environment light (just like all other light sources) affects all shapes, whether using Phong lighting model (`Material` node) or PBR (`PhysicalMaterial` node).

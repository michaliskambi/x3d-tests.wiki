The changes described in this page are grouped in "waves". Each "wave" is something that should be applied completely on the specification, as only when the complete "wave" is applied the specification remains consistent, that is: new features and old features make sense 100%.

I will try to keep this page concise and precise. A discussion of alternative ideas, and why the ideas below 
were chosen, is on a separate page [[How to add PBR to X3D?]].

Table Of Contens:

* [1st wave: enhancements to materials](#1st-wave-enhancements-to-materials)
  * [New abstact node X3DOneSidedMaterialNode](#new-abstact-node-x3donesidedmaterialnode)
  * [Enhanced Material node](#enhanced-material-node)
  * [New PhysicalMaterial node](#new-physicalmaterial-node)
* [2nd wave: allow 2-sided materials to benefit from 1st wave enhancements](#2nd-wave-allow-2-sided-materials-to-benefit-from-1st-wave-enhancements)
  * [New GenericTwoSidedMaterial](#new-generictwosidedmaterial)
* [3rd wave: enhancements to lights](#3rd-wave-enhancements-to-lights)

# 1st wave: enhancements to materials

This enhances "Shape" component ( http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html ) with new material features. The enhancements bring:

- Normalmaps, as important feature for all material calculation in 20th century (for both PBR and Phong lighting models).
- PBR (physical-based rendering) in a way that is constent to the existing Phong lighting model, and that allows to convert glTF materials to X3D in straightforward fashion.
- Phong Material enhancements, that allows to vary all Phong material parameters (diffuse, specular, emissive...) across a surface. (This enhancements makes `CommonSurfaceShader` no longer useful, we effectively take some of [CommonSurfaceShader](https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_common_surface_shader) ideas and add them to the existing `Material`).
- Keep backward-compatibility of course, so old models using existing nodes and materials will keep working as-is, using Phong lighting model. Authors can (but don't have to) gradually use new features, adding new textures to existing materials, and/or converting Phong `Material` to `PhysicalMaterial` (there is no automatic conversion possible, this has to be done by a human, as the results are inevitably different).

## New abstact node X3DOneSidedMaterialNode

```
X3DOneSidedMaterialNode : X3DMaterialNode {
  # inherited from X3DNode
  SFNode [in,out] metadata NULL [X3DMetadataObject

  # new features
  SFNode [in,out] normalTexture NULL # Allowed: X3DTextureNode
  SFInt32 [in,out] normalTextureCoordinatesId 0
}
```

`normalTexture` provides normals over a surface. They normals are provided in *tangent space*. XYZ of each normal is calculated in the fragment shader from texture RGB, like `normal.xyz = texture.rgb * vec3(2,2,2) - vec3(1,1,1)`. That is, red color component is linearly mapped from [0..1] to [-1..1] range and represents X axis of the normal vector, and analogously green/blue color components are mapped to Y/Z.

Hint: A normalmap texture is typically blueish, since most of the normals on a more-or-less smooth surface revolve around (0,0,1), thus the texture colors revolve around (0.5,0.5,1).

The normals are specified in a tangent space, where (0,0,1) vector is pointing perfectly outward (orthogonally) from a polygon.

Authors should provide `normalTexture` alpha as opaque (for max cross-browser compatibility), unless author wishes to use some browser-specific extension. That is, the texture file should either have no alpha channel, and have it filled with value = 1.0. Browsers shall either ignore this alpha channel, or use it for browser-specific enhancements.

Some browsers may allow special enhancements here:

- CGE allows to use `normalTexture` alpha for a height map, and adds `heightScale` (or something similar, TODO, for now it's `Appearance.heightMapScale`, see https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_bump_mapping ), to perform parallax bump mapping.

- X3DOM can add here `displacementTexture` and friends (`displacementXxx`), see https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_bump_mapping 

## Enhanced Material node

```
Material : X3DOneSidedMaterialNode {
  # See current X3D specification for existing Material fields

  # Note that it descends from X3DOneSidedMaterialNode, so contains also new normalXxx fields

  # New fields
  SFNode [in,out] diffuseTexture NULL # Allowed: X3DTextureNode
  SFInt32 [in,out] diffuseTextureCoordinatesId 0
  SFNode [in,out] specularTexture NULL # Allowed: X3DTextureNode
  SFInt32 [in,out] specularTextureCoordinatesId 0
  SFNode [in,out] emissiveTexture NULL # Allowed: X3DTextureNode
  SFInt32 [in,out] emissiveTextureCoordinatesId 0
  SFNode [in,out] shininessTexture NULL # Allowed: X3DTextureNode
  SFInt32 [in,out] shininessTextureCoordinatesId 0 
}
```

The RGB channels of `diffuseTexture`, `specularTexture` and `emissiveTexture` are multiplied by the corresponding `diffuseColor`, `specularColor`, `emissiveColor` before being used in the current lighting calculation. (Material node still follows the existing Phong lighting calculation as specified in X3D.)

The alpha channel of a `diffuseTexture` is multiplied by the _Material alpha_, where _alpha_ is just another   term for "opacity" and equals `1.0 - transparency`. (Thus the `diffuseTexture` is actually `diffuseAlphaTexture`, but calling it as such would seem to only bring confusion. This is consistent with glTF that says it's `baseColorTexture` alpha is just used for the final alpha used for rendering.)

Authors should provide `normalTexture` alpha as opaque (for max cross-browser compatibility), unless author wishes to use some browser-specific extension. That is, the texture file should either have no alpha channel, and have it filled with value = 1.0. Browsers shall either ignore this alpha channel, or use it for browser-specific enhancements.

The alpha channel of the remaining textures should be provided as opaque, and browsers shall ignore it, in short. For a full description, see the above `normalTexture` alpha description.

## New PhysicalMaterial node

```
PhysicalMaterial : X3DOneSidedMaterialNode {
  # Note that it descends from X3DOneSidedMaterialNode, so contains also new normalXxx fields

  # New fields
  SFNode [in,out] baseTexture NULL # Allowed: X3DTextureNode
  SFInt32 [in,out] baseTextureCoordinatesId 0
  # TODO: And so on, for the rest of glTF PBR material fields.
}
```

The `PhysicalMaterial` configures the parameters to calculate lighting using physical-based equations. The exact equations follow current glTF 2.0 specification.

# 2nd wave: allow 2-sided materials to benefit from 1st wave enhancements

## New GenericTwoSidedMaterial

TODO: A better name?

```
GenericTwoSidedMaterial : X3DMaterialNode {
  SFNode [in,out] front NULL # Allowed: X3DOneSidedMaterialNode
  SFNode [in,out] back NULL # Allowed: X3DOneSidedMaterialNode
}
```

This a new, more generalized version of the standard `TwoSidedMaterial`.

The following situations are allowed (rendering result is undefined in other cases) :

- `front` and `back` are both `NULL`,
- `front` and `back` both point to a `Material` node (thus, use Phong lighting model),
- `front` and `back` both point to a `PhysicalMaterial` node (thus, use PBR).

In other words, both `front` and `back` should point to a material node of the same final class.

A `GenericTwoSidedMaterial` with both `front` and `back` equal `NULL` behaves exactly like a `NULL` value provided to `Appearance.material`. In other words, shape is unlit.

# 3rd wave: enhancements to lights

This adds a new light source type (extending the "Lighting" component http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting.html#DirectionalLight ), that uses a cubemap to define environment light (using `X3DEnvironmentTextureNode` defined by the "Cube map environmental texturing" component).

```
EnvironmentLight : X3DChildNode {

  # New fields
  SFNode [in,out] image # Allowed values: X3DEnvironmentTextureNode
  # TODO: more fields
}
```

TODO: Add the rest of necessary fields from https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Vendor/EXT_lights_image_based

TODO: or maybe it can derive from X3DLightNode, and reuse it's `color`, `on` and so on?

The environment light (just like all other light sources) affects all shapes, whether using Phong lighting model (`Material` node) or PBR (`PhysicalMaterial` node).

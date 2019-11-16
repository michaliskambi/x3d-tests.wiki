This page is the 3rd part (out of 3) of the [[Include PBR (PhysicalMaterial and related concepts) in the official X3D specification]] series. It describes the actual proposed X3D specification changes.

**The changes described in this page are grouped in _"waves of changes"_**.

- Each "wave" is something that should be applied completely on the specification, as only when the complete "wave" is applied the specification remains consistent, that is: new features and old features make sense 100% and everything connects with each other.

- "Waves" may also serve as a guideline (as iterations) for implementations. It makes sense to implement 1st wave, test it, then implement 2nd wave, and so on. It's not the only possible approach (you can e.g. implement `PhysicalMaterial` earlier, and enhance Phong `Material` later), so it's just a guideline, not a rule :)

**Credits** go to everyone with whom _Michalis_ was speaking about PBR. In particular, _Andreas Plesch_ contributed to this a lot, many things below are Andreas' propositions or were born in the discussion between Michalis and Andreas on the _x3d-public mailing list_.

**Examples** are in https://github.com/michaliskambi/x3d-tests/tree/master/pbr . Not much now -- there will be more.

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
  * [New GenericTwoSidedMaterial](#new-generictwosidedmaterial)
* [4th wave: environment lights](#4th-wave-environment-lights)

# 1st wave: enhancements to materials and texturing

This enhances "Shape" component ( http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html ) and "Texturing" with new  features. The enhancements bring:

- Normalmaps, as important feature for all material calculation in 20th century (for both PBR and Phong lighting models).
- Phong Material enhancements, that allows to vary all Phong material parameters (diffuse, specular, emissive...) across a surface. (This enhancements makes `CommonSurfaceShader` no longer useful, we effectively take some of [CommonSurfaceShader](https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_common_surface_shader) ideas and add them to the existing `Material`).
- Keep backward-compatibility of course, so old models using existing nodes and materials will keep working as-is, using Phong lighting model. Authors can (but don't have to) gradually use new features, adding new textures to existing materials, and/or converting Phong `Material` to `PhysicalMaterial` (there is no automatic conversion possible, this has to be done by a human, as the results are inevitably different).

## New abstract node X3DSingleTextureNode

This is the abstract type that intuitively means "any texture except MultiTexture".

Descends from `X3DTextureNode`.

Becomes an ancestor of all the nodes that currently descend from `X3DTextureNode`, *except* `MultiTexture`. So `MultiTexture` still descends directly from `X3DTextureNode`, not from `X3DSingleTextureNode`.

## New prose (in the texturing component): Choosing texture coordinates / transformations (how the `xxxTextureChannel` works)

**Choosing a texture channel:**

Every field `SFInt32 xxxTextureChannel` specifies which texture coordinates are to be used by the texture `SFNode xxxTexture` in the same node. For example, setting `diffuseTextureChannel` to 5 indicates that the 6th (since we count from zero) set of texture coordinates are used to apply `diffuseTexture` texture.

Every texture (diffuse, specular, normal, base...) may refer to a texture coordinate. Multiple textures may refer to the same texture coordinate.

The "texture coordinates" we talk about here are specified inside the `texCoord` fields of various geometry nodes (in particular `X3DComposedGeometryNode` node defines `texCoord`, and `X3DComposedGeometryNode` is an ancestor of many geometry nodes, including commonly used `IndexedFaceSet`). 

* If a `texCoord` specifies `MultiTextureCoordinate` node, then the `xxxTextureChannel` is a 0-based index into the `MultiTextureCoordinate.texCoord` list.

* If a `texCoord` specifies other node (like `TextureCoordinate` or `TextureCoordinateGenerator`) then we have only 1 texture coordinate set, with index 0. Author can use 0 to indicate these texture coordinates.

In any case, `xxxTextureChannel` can also be -1, which means always "default texture coordinate calculation, depending on geometry type". The "default texture coordinates" are described at each geometry node, e.g. `IndexedFaceSet`, `Box`, `Sphere` all have a different algorithms for default texture coordinates. 

If a texture `xxxTextureChannel` is too large, it means that that the last possible texture coordinate node is used (or we use default texture coordinates, if no other are available).

The `xxxTextureChannel` also indicates which set of texture coordinate transformations are used. Texture coordinate transformations are specified inside `Appearance.textureTransform`. 

* If it contains `MultiTextureTransform` node, then `xxxTextureChannel` is a zero-based index into the list of `MultiTextureTransform.textureTransform`, 

* otherwise we have only 1 texture transformation, with index 0.

In any case, `xxxTextureChannel` can also be -1, which means always "do not transform these texture coordinates". If the `xxxTextureChannel` is larger than the possible index defined below (e.g. `MultiTextureTransform.textureTransform` has 2 items, but `xxxTextureChannel` is 2 or larger) then no transformation (i.e. identity) is used.

Note that the behaviour when `xxxTextureChannel` is too large (larger than `MultiTextureCoordinate.texCoord` or `MultiTextureTransform.textureTransform`) is consistent with current X3D multi-texturing specification, see the description of `MultiTextureCoordinate` and `MultiTextureTransform`. Note that the [X3D multi-texturing specification has bugs](https://castle-engine.io/x3d_multi_texturing.php), in particular some sentences relevant to `MultiTextureCoordinate` and placed in the description of `MultiTextureTransform` and vice-versa. To make it clear:

* For the purpose of the text below, a single `X3DTextureCoordinateNode` (not `MultiTextureCoordinate`) present inside geometry `texCoord` field is equivalent to placing this node as the only child of `MultiTextureCoordinate`. That is, these two constructs (in X3D classic encoding) are equivalent:


    ```
    IndexedFaceSet {
      texCoord TextureCoordinate { ... }
    }

    IndexedFaceSet {
      texCoord MultiTextureCoordinate {
        texCoord [
          TextureCoordinate { ... }
        ]
      }
    }
    }
    ```

* Similarly, for the purpose of the text below, a single `X3DTextureTransformNode` (not `MultiTextureTransform`) present inside `Appearance.textureTrasform` field is equivalent to placing this node as the only child of `MultiTextureTransform`. That is, these two constructs (in X3D classic encoding) are equivalent:


    ```
    Appearance {
      textureTransform TextureTransform { scale 10 10 }
    }

    Appearance {
      textureTransform MultiTextureTransform {
        textureTransform [
          TextureTransform { scale 10 10 }
        ]
      }
    }
    ```

    Note that this differs from one `MultiTexture` node behavior (which is a deprecated multi-texturing approach, see below). In case of `MultiTexture`, the X3D specification says that "_If using a MultiTexture node with a geometry node without a MultiTextureTransform node, identity matrices are assumed for all channels_". We deliberately do not place such limitation on `xxxTextureChannel` behavior, as it serves no purpose (it doesn't make things easier for X3D authors or browser implementors).

* If `xxxTextureChannel` is >= than the count of nodes inside `MultiTextureCoordinate.texCoord`, then the effect is exactly the same as if the last item on the `MultiTextureCoordinate.texCoord` list was replicated as many times as necessary. Moreover, if there is no "last item" (which means that there are no texture coordinates at all) then the _default texture mapping_ is used. The _default texture mapping_ is specified at each X3D geometry node specification (e.g. `IndexedFaceSet` adjusts the 2D texture to two largest bounding box axes).

* If `xxxTextureChannel` is >= than the count of nodes inside `MultiTextureTransform.textureTransform`, then the effect is exactly the same as if `MultiTextureTransform.textureTransform` list contained "identity transformations" at the end, as many times as necessary.

*Historic Note:* Earlier Michalis and Andreas were considering a different approach, where we would add "channel" field to [X3DTextureCoordinateNode](http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html#X3DTextureCoordinateNode) and [X3DTextureTransformNode](http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html#X3DTextureTransformNode) . After a lot of thinking (see here for a long list of arguments: https://github.com/michaliskambi/x3d-tests/wiki/How-to-add-PBR-to-X3D%3F#textures-in-materials-require-access-to-possibly-multiple-texture-coordinates-on-a-mesh-do-we-use-multitexturecoordinate-for-it-or-something-else ) I decided to not do this, for now.

## New abstract node X3DOneSidedMaterialNode

This node defines common properties useful for a material calculation, but independent of the lighting model (Phong or physical). 

It is called "one-sided" because it only concerns how a one side of the mesh looks like (in contrast to `TwoSidedMaterial` or `GenericTwoSidedMaterial` that has separate descriptions for front and back side). This does not mean that only one side of the mesh is displayed: whether we display back faces of the mesh is determined by the `solid` field at various geometry nodes, and it's completely independent of the material type used. If a mesh has `solid` set to `FALSE` and it uses `X3DOneSidedMaterialNode`, then simply the same material parameters are used to render both sides of the mesh.

```
X3DOneSidedMaterialNode : X3DMaterialNode {
  # inherited from X3DNode
  SFNode [in,out] metadata NULL [X3DMetadataObject

  # new features
  SFNode [in,out] normalTexture NULL # Allowed: X3DSingleTextureNode
  SFInt32 [in,out] normalTextureChannel -1

  SFColor [in,out] emissiveColor  0 0 0 [0, 1] # this field is moved from Material to this node
  SFNode [in,out] emissiveTexture NULL # Allowed: X3DSingleTextureNode
  SFInt32 [in,out] emissiveTextureChannel -1 
}
```

`normalTexture` provides normals over a surface. 

* Each normal is a 3D vector (direction). XYZ of each normal can be calculated (usually in the fragment shader) from texture RGB color, using an equation `normal.xyz = texture.rgb * vec3(2,2,2) - vec3(1,1,1)`. That is, red color component is linearly mapped from [0..1] to [-1..1] range and represents the X axis of the normal vector. Analogously green component is mapped to Y, and blue component is mapped to Z.

* The normals are provided in the *tangent space*. In tangent space, (0,0,1) vector is pointing perfectly outward (orthogonally) from a polygon. The vectors (1,0,0) and (0,1,0) point along the surface, in the direction determined by how the normalmap texture coordinates are applied. (TODO: explain this better.)

* Note (this may help clarify some doubts about the above statements): A correct normalmap texture is typically blueish, since most of the normals on a more-or-less smooth surface revolve around (0,0,1), thus the texture colors revolve around (0.5,0.5,1).

* Note that the per-vertex or per-face normal vectors (as provided in the `Normal` node) still matter, even when normalmap is used. The normalmap is expressed in "tangent space", in which the (0,0,1) vector is equivalent to the normal vector provided per-face or per-vertex. 

- In the future we may add to the standard a way to provide explicit "tangent" vector. Then implementation has both "tangent" and "normal" vector explicitly given, and can calculate "bitangent" vector by a cross-product. The "tangent", "bitangent" and "normal" vectors together define the 3 axes on the "tangent space". Right now, the implementation should simply calculate tangent vectors using a standard algorithm (various tools advise or follow the "MikkTSpace algorithm", see glTF: https://github.com/KhronosGroup/glTF/tree/master/specification/2.0 , Blender: https://archive.blender.org/wiki/index.php/Dev:Shading/Tangent_Space_Normal_Maps/ ).

Authors should provide `normalTexture` alpha channel as opaque (for max cross-browser compatibility), unless author wishes to use some browser-specific extension. That is, the texture file should either have no alpha channel, and have it filled with value = 1.0. Browsers shall either ignore this alpha channel, or use it for browser-specific enhancements.

The `normalTextureChannel` specifies which texture coordinates are to be used by this texture. See the description of "Choosing a texture coordinate channel" in the section above about `xxxTextureChannel` fields.

*Possible room for implementation-specific extensions*: Some browsers may allow special enhancements here:

- CGE allows to use `normalTexture` alpha for a height map, and will adds `SFFloat heightScale` (for now it's in `Appearance.heightMapScale`, see https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_bump_mapping ), to perform parallax bump mapping.

- X3DOM can add here `displacementTexture` and friends (`displacementXxx`) to this abstract node, see https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_bump_mapping 

- Generally, stuff that isn't related to lighting model (Phong or PBR) goes here.

The `emissiveTexture` RGB channel is multiplied with the `emissiveColor` to yield the `emissive` parameter. It's exact interpretation of the `emissive` parameter depends on the lighting model (see below for interpretation in case of `PhysicalMaterial`, and see the existing "Lighting" component for interpretation in case of Phong `Material`). If the `emissiveTexture` is NULL, then `emissive` parameter is just equal to `emissiveColor`.

Note: `emissiveColor` and `emissiveTexture` defined this way are 
1. backward-compatible with existing X3D 3, that has `emissiveColor` (default zero) in `Material`
2. trivially compatible with glTF 2.0, that has `emissiveFactor` (default zero) and `emissiveTexture`.

TODO: Summing up this node with `PhysicalMaterial`, we miss one property of glTF material: `occlusionTexture`.

TODO: Should we move `transparency` to this node too? Currently `Material` and `PhysicalMaterial` both define `transparency` in the same way. Is there a future use-case for materials without a `transparency` field? If not, just move `transparency` here.

## Enhanced Material node

```
Material : X3DOneSidedMaterialNode {
  # See current X3D specification for existing Material fields

  # Note that it descends from X3DOneSidedMaterialNode,
  # so contains also new normalXxx and emissiveXx fields

  # New fields
  SFNode [in,out] ambientTexture NULL # Allowed: X3DSingleTextureNode
  SFInt32 [in,out] ambientTextureChannel -1
  SFNode [in,out] diffuseTexture NULL # Allowed: X3DSingleTextureNode
  SFInt32 [in,out] diffuseTextureChannel -1
  SFNode [in,out] specularTexture NULL # Allowed: X3DSingleTextureNode
  SFInt32 [in,out] specularTextureChannel -1
  SFNode [in,out] shininessTexture NULL # Allowed: X3DSingleTextureNode
  SFInt32 [in,out] shininessTextureChannel -1
}
```

The RGB channels of `diffuseTexture`, `specularTexture` and `emissiveTexture` are multiplied by the corresponding `diffuseColor`, `specularColor`, `emissiveColor` before being used in the current lighting calculation. 

The `shininessTexture` and `ambientTexture` are treated as intensity (grayscale) textures. Their intensity is multiplied with the (accordingly) `shininess` (once it's normalized to [0..1] range) or `ambientIntensity` factor of the `Material`. Authors should either provide a grayscale texture file for these textures, or an RGB texture with all 3 components (red, green, blue) equal.

* Note that the `Material` node still follows the existing Phong lighting calculation as specified in X3D. The above parameters just allow to provide these values in more detailed fashion, e.g. this way the material may be partially shiny, partially matte.

* Note that the `ambientIntensity` is multiplied with `diffuseColor`, according to the existing X3D 3 spec. After our modifications, both of them can be affected by textures. This means that the final equation for `ambient` term in lighting model is `vec3(ambientIntensity) * ambientTexture.rgb * diffuseColor * diffuseTexture.rgb`. 

    An obvious optimization in the shader implementation is it calculate `diffuse = diffuseColor * diffuseTexture.rgb` once, before the rest of the lighting equation, then calculate `ambient = ambientIntensity * ambientTexture.rgb * diffuse`.

The alpha channel of a `diffuseTexture` is multiplied by the _Material alpha_, where _alpha_ is just another  term for "opacity" and equals `1.0 - transparency`. 

* Note: The `diffuseTexture` is actually `diffuseAlphaTexture`, CommonSurfaceShader even has a name `multiDiffuseAlphaTexture` for it. But calling it as such seems to be more confusing than helpful. 

* This is consistent with glTF that says it's `baseColorTexture` alpha is just used for the final alpha used for rendering. `PhysicalMaterial.baseTexture` will be consistent with `Material.diffuseTexture` in this regard.

The alpha channel of the other textures (`ambientTexture`, `specularTexture`, `emissiveTexture`, `shininessTexture`): 

* This follows the same pattern as `normalTexture` alpha documented above.

* Authors should provide alpha as opaque (for max cross-browser compatibility), unless author wishes to use some browser-specific extension. That is, the texture file should either have no alpha channel, and have it filled with value = 1.0. Browsers shall either ignore this alpha channel, or use it for browser-specific enhancements.

## Clarify what happens with Appearance.texture and MultiTextureXxx nodes

New models, whenever possible, are advised to provide textures only using the new texture "slots" inside the material, `Material.xxxTexture` fields (and models using custom shaders should continue to provide textures to shaders, as SFNode/MFNode fields inside shader nodes -- no change here). _This means that `MultiTexture` node and `Appearance.texture` field are deprecated in the new spec._

(But `MultiTextureCoordinate` and `MultiTextureTransform` nodes are completely fine, still very useful, not deprecated.)

_Reasoning_: The reasons why texture slots in materials allow only `X3DSingleTextureNode` (thus, `MultiTexture` is invalid there) are in https://github.com/michaliskambi/x3d-tests/wiki/How-to-add-PBR-to-X3D%3F#how-does-this-relate-to-the-existing-x3d-multi-texturing-nodes . In short, `MultiTexture` specification is poor, we don't need this complication (glTF and Unity materials don't have it), and we can later add this in new X3D versions without breaking anything.

Be aware that new approach *does not* cover 100% of previous use-cases (in case you used `MultiTexture` with multiple textures). But the `MultiTexture` node and `Appearance.texture` will keep working in 100% backward-compatible manner. We will identify the relevant use-cases of `MultiTexture` and expose them in a better way in the future specification versions.

The exact behavior of `MultiTexture` node and `Appearance.texture`, in light of above changes:

A. If a texture is specified inside the `Appearance.texture`, but `Appearance.material` is `Material`, and the existing `Material.diffuseTexture` is not NULL, then `Appearance.texture` is ignored.

B. Otherwise, if a texture is specified inside the `Appearance.texture`, but `Appearance.material` is `PhysicalMaterial`, and the existing `PhysicalMaterial.baseTexture` is not NULL, then `Appearance.texture` is ignored again.

C. Otherwise, if a texture is specified inside the `Appearance.texture`, it shall:

1. perform the same function as `Material.diffuseTexture` (if the `Appearance.material` is `Material`),
2. or `PhysicalMaterial.baseTexture` (if the `Appearance.material` is `PhysicalMaterial`, coming in 2nd wave),
3. or be applied on an unlit material (if the `Appearance.material` is NULL).

Note about C.1 - Using the texture for "diffuse" follows the "Lighting" equations in X3D 3, so backward-compatibility is preserved.

Note C.3 - The "unlit material" behaves exactly the same as `Appearance.material` = NULL case in the current specification. It can be equivalently expressed as a `Material` node that is "pure emissive".

```
Material {
  ambientIntensity 0
  diffuseColor 0 0 0
  specularColor 0 0 0
  emissiveColor 1 1 1
  # the rest of the fields are equal to their default values
}
```

*Future note*: We may think about explicit `UnlitMaterial` node. glTF has it as an extension: https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Khronos/KHR_materials_unlit . 

*Implementation notes:* CGE right now auto-detects when a regular `Material` is "pure emissive" (has zero ambientIntensity, diffuse, specular) to optimize materials that satisfy these conditions, and in some cases (e.g. unlit 2D games) this makes a huge difference in efficiency. I would encourage other implementations to try it also.

Note about C - In this case, the values of `Material.diffuseTextureChannel` or `PhysicalMaterial.baseTextureChannel` are ignored. The texture coordinates/transformations are chosen following X3D multi-texturing spec (which is actually very consistent with what we do in case of `xxxTextureChannel` fields). *This allows full backward-compatibility, even when the Appearance.texture is MultiTexture.*

* In this case geometry `texCoord` will probably be a single node, `MultiTextureCoordinate`, and `Appearance.textureTransform` will probably be a single node (or nothing), `MultiTextureTransform`. 

* The result of multi-texture mixing (multiplying, adding, and more) shall be calculated and used for a "diffuse" factor in the lighting equations, in case of Phong lighting. This is 100% backward-compatible.

# 2nd wave: Add physical-based rendering (PBR) material

This adds a new feature (to "Shape" component):

- PBR (physical-based rendering) in a way that is constent to the existing Phong lighting model, and that allows to convert glTF materials to X3D in straightforward fashion.

## New PhysicalMaterial node

```
PhysicalMaterial : X3DOneSidedMaterialNode {
  # Note that it descends from X3DOneSidedMaterialNode,
  # so contains also new normalXxx and emissiveXx fields

  # New fields
  SFFloat [in,out] transparency 0 # Allowed range:  [0,1]

  SFColor [in,out] baseColor 1 1 1 # Allowed range: [0,1]
  SFNode [in,out] baseTexture NULL # Allowed: X3DSingleTextureNode
  SFInt32 [in,out] baseTextureChannel -1

  SFFloat [in,out] metallicFactor 1 # Allowed range: [0,1]
  SFFloat [in,out] roughnessFactor 1 # Allowed range: [0,1]
  SFNode [in,out] metallicRoughnessTexture NULL # Allowed: X3DSingleTextureNode
  SFInt32 [in,out] metallicRoughnessTextureChannel -1
}
```

The `PhysicalMaterial` configures the parameters to calculate lighting using physical-based equations. It can be used in the same place as `Material`: inside `Appearance.material`.

For the purpose of the following specification, we define:

* `base` (RGB color) to be a multiplication of `baseTexture` RGB channel with the `baseColor`.
* `metallic` to be a multiplication of `metallicFactor` with the _Blue_ texture channel of `metallicRoughnessTexture`.
* `roughness` to be a multiplication of `roughnessFactor` with the _Green_ texture channel of `metallicRoughnessTexture`.

If the `baseTexture` is NULL, then `base` is just equal to `baseColor`. If the `metallicRoughnessTexture` is NULL, then `metallic` and `roughness` are just equal to `metallicFactor` and `roughnessFactor`.

The _Red_ and _Alpha_ channels of the `metallicRoughnessTexture` are ignored.

The final alpha, used for blending or alpha-test, is calculated as `baseTexture` alpha channel multiplied with the opacity (`1.0 - transparency`). This is consistent with the behaviour of `diffuseColor`, `diffuseTexture` and `transparency` on Phong `Material`.

The material parameters define inputs for [BRDF](https://en.wikipedia.org/wiki/Bidirectional_reflectance_distribution_function).

TODO: The following is for now just directly copied from the glTF specification:

> The metallic-roughness material model is defined by the following properties:
>
> * baseColor - The base color of the material
> * metallic - The metalness of the material
> * roughness - The roughness of the material
>
> The base color has two different interpretations depending on the value of metalness. When the material is a metal, the base color is the specific measured reflectance value at normal incidence (F0). For a non-metal the base color represents the reflected diffuse color of the material. In this model it is not possible to specify a F0 value for non-metals, and a linear value of 4% (0.04) is used.
>
> The following equations show how to calculate bidirectional reflectance distribution function (BRDF) inputs (cdiff, F0, ?) from the metallic-roughness material properties. In addition to the material properties, if a primitive specifies a vertex color using the attribute semantic property COLOR_0, then this value acts as an additional linear multiplier to baseColor.
>
> const dielectricSpecular = rgb(0.04, 0.04, 0.04)
>
> const black = rgb(0, 0, 0)
>
> cdiff = lerp(baseColor.rgb * (1 - dielectricSpecular.r), black, metallic)
>
> F0 = lerp(dieletricSpecular, baseColor.rgb, metallic)
>
> ? = roughness ^ 2

TODO: Define exact equations for lighting using the above terms. The equations for lighting (I see that they are non-normative in glTF) are in https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#appendix-b-brdf-implementation .

Note: this node, deliberately, uses the same terms with the same interpretation as [glTF 2.0 material](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#metallic-roughness-material). Converting glTF 2.0 material with model "pbrMetallicRoughness" to the X3D node `PhysicalMaterial` is a straightforward copy of the relevant fields.

Implementation notes: See X3DOM implementation, the shader (GLSL) code in
* https://github.com/x3dom/x3dom/blob/webVR/src/shader/ShaderPBRMaterial.js (but this one just calculates diffuse from `baseColor`)
* Search https://github.com/x3dom/x3dom/blob/webVR/src/shader/ShaderDynamic.js for `properties.PBR_MATERIAL`, this applies metallic, roughness.

TODO: Check how X3DOM matches the glTF-suggested lighting equations to calculate BRDF ( https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#appendix-b-brdf-implementation ).

# 3rd wave: allow 2-sided materials to benefit from previous waves enhancements

## New GenericTwoSidedMaterial

TODO: A better name? "Generic" prefix seems not precise enough.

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

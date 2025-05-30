This page is the 2nd part (out of 3) of the [[Include PBR (PhysicalMaterial and related concepts) in the official X3D specification]] series. It's a collection of thoughts, documenting the "rationate" behind some decisions in [[Specification changes, to include PBR and related features]].

Table of Contents:

* [Introduction](#introduction)
* [PhysicalMaterial fields, and other small changes with respect to the paper](#physicalmaterial-fields-and-other-small-changes-with-respect-to-the-paper)
* [What about lights?](#what-about-lights)
* [What to do with CommonSurfaceShader and Material?](#what-to-do-with-commonsurfaceshader-and-material)
* [What to do with the existing Appearance.texture field?](#what-to-do-with-the-existing-appearancetexture-field)
* [Where to specify normalmaps?](#where-to-specify-normalmaps)
* [How does this relate to the existing X3D multi-texturing nodes?](#how-does-this-relate-to-the-existing-x3d-multi-texturing-nodes)
* [Not all geometry nodes have a texCoord field, is this a problem?](#not-all-geometry-nodes-have-a-texcoord-field-is-this-a-problem)
* [Obsolete: Textures in materials require access to (possibly) multiple texture coordinates on a mesh. Do we use MultiTextureCoordinate for it, or something else?](#obsolete-textures-in-materials-require-access-to-possibly-multiple-texture-coordinates-on-a-mesh-do-we-use-multitexturecoordinate-for-it-or-something-else)
* [Obsolete: Additional clarifications what happens when there are too few entries for MultiTextureCoordinate/Transform](#obsolete-additional-clarifications-what-happens-when-there-are-too-few-entries-for-multitexturecoordinatetransform)
* [Obsolete: Why not force the xxxTextureChannel to be &gt;= 0?](#obsolete-why-not-force-the-xxxtexturechannel-to-be--0)
* [The new "mapping" field - a summary](#the-new-mapping-field---a-summary)
* [Why do we need new X3DOneSidedMaterialNode, cannot we add fields like emissiveXxx to X3DMaterialNode?](#why-do-we-need-new-x3donesidedmaterialnode-cannot-we-add-fields-like-emissivexxx-to-x3dmaterialnode)
* [Should "transparency" field be present in the abstract material X3DOneSidedMaterialNode? Right now it is repeated in Material, PhysicalMaterial, UnlitMaterial. Why? E.g. emissiveColor is just present in X3DOneSidedMaterialNode?](#should-transparency-field-be-present-in-the-abstract-material-x3donesidedmaterialnode-right-now-it-is-repeated-in-material-physicalmaterial-unlitmaterial-why-eg-emissivecolor-is-just-present-in-x3donesidedmaterialnode)
* [Can we relax the constraint of "same texture nodes in backMaterial"?](#can-we-relax-the-constraint-of-same-texture-nodes-in-backmaterial)
* [Does it make sense that UnlitMaterial also has normalTexture?](#does-it-make-sense-that-unlitmaterial-also-has-normaltexture)
* [Why is ambientParameter multiplied by diffuseColor, not diffuseParameter?](#why-is-ambientparameter-multiplied-by-diffusecolor-not-diffuseparameter)
* [Is the equation to apply occlusion correct?](#is-the-equation-to-apply-occlusion-correct)
* [Can we make texture "mapping" using DEF / USE?](#can-we-make-texture-mapping-using-def--use)

# Introduction

This page documents our proposition how to include PBR (Physically-Based Rendering) to the X3D standard. It's written by Michalis, incorporating a lot of information from our talk with Andreas Plesch on x3d-public (thank you!).

**Summary**:

* Let's include in X3D the nodes `PhysicalMaterial` and `PhysicalEnvironmentLight` presented in the paper [A unified GLTF/X3D extension to bring physically-based rendering to the web](https://instantuv.org/wp-content/uploads/2017/03/pbr2016.pdf) by Timo Sturm, Miguel Sousa, Maik Thöner, Max Limper. (Although renaming `PhysicalEnvironmentLight` -> `EnvironmentLight`).
* A concise summary of what this paper proposes for X3D: http://web3d.org/pipermail/x3d-public_web3d.org/2017-December/007892.html
* We should adjust the paper concepts to follow as-closely-as-possible to what is currently accepted in the glTF 2.0 standard.
* The existing `Material` should stay backward-compatible and indicate Phong (not PBR) lighting model. It should be extended to allow specifying most factors as a texture too (similar to how `CommonSurfaceShader` does it).
* Let's add to `Appearance` a way to configure normalmaps, similar to  CGE [Appearance.normalMap extension](https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_bump_mapping). Normalmaps make sense for both Phong and PBR lighting models, so they should be specified outside of `Material` or `PhysicalMaterial`.
* The discussion about PBR necessarily overlaps a bit with the discussion about "what to do with `CommonSurfaceShader` features". IMHO: We don't need `CommonSurfaceShader` in X3D anymore, we should instead extend `Material` and `Appearance` as described above, and add `PhysicalMaterial` that is an alternative to `Material`. This way we obtain the `CommonSurfaceShader` features, but we keep Phong `Material` backward-compatible, and we have two consistent alternative material nodes: `Material` and `PhysicalMaterial`.

# PhysicalMaterial fields, and other small changes with respect to the paper

* Paper says that if a texture is present in `PhysicalMaterial` (like `albedoMap`), then it *replaces* the value of `albedoFactor`. Let's change it to *texture is multiplied by the factor*. Why?
    1. It is more useful this way,
    2. It is consistent with how `CommonSurfaceShader` behaves and how standard `Material` should behave (see [[Make RGB and grayscale textures treatment consistent]]), which is in turn consistent with how other software makes Phong lighting model available,
    3. It is consistent with glTF 2.0: https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#metallic-roughness-material - mentions that factor is a multiplier if texture is present.

* `PhysicalMaterial` paper proposes fields named `xxxMap`. Let's change their names to `xxxTexture`, e.g. `albedoTexture`, because
    1. It is consistent with `CommonSurfaceShader`,
    2. It is consistent with glTF.

* The following set of fields would make `PhysicalMaterial` consistent with glTF 2.0 (thank you to Andreas):

    ```
    baseColorFactor/Texture (was albedo)
    metallicFactor
    roughnessFactor
    metallicRoughnessTexture (combined)
    emissiveFactor
    occlusionTexture
    normalTexture
    normalSpace # not in glTF
    normalBias # not in glTF
    ```

    Michalis wonders:
    * Are we sure we want 3 normalXxx fields inside `PhysicalMaterial`, not `Appearance`? Normalmaps make equal sense in all lighting models (Phong, PBR).
    * Are we sure we want `normalSpace`, `normalBias` at all?

* Note that all `xxxTexture` fields require also `xxxTextureCoordinatesId` in X3D (default 0), to be able to associate them with texture coordinates in geometry "texCoord" field (like `IndexedFaceSet.texCoord`). This convention is already used by [CommonSurfaceShader](https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_common_surface_shader). This way:
    1. Authors can use `MultiTextureCoordinate` there, to provide multiple texture coordinates for a mesh.
    2. Authors can share texture coordinates. E.g. if the normalmap has the same texture coordinates as diffuse texture (very common), then just leave `normalTextureCoordinatesId` = 0 and `diffuseTextureCoordinatesId` = 0.

# What about lights?

Lights in glTF:

* glTF specification does not define lights.
* Image based lighting (IBL) is often used in glTF viewers.
* `EnvironmentLight` X3D node is sensible (paper by Timo proposes `PhysicalEnvironmentLight`, but possibly we can strive for more general).
* There is an extension:

    * https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Khronos/KHR_lights_punctual . It defines point, directional and spot lights, largely compatible with X3D lights but has a different recommended attenuation law, and required non-rendering/culling beyond the max. distance. The extension is supported by the glTF blender exporter. There is no ambient light. *(Thanks go to Andreas Plesch for this information, posted mail on x3d-public.)*

    * https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Vendor/EXT_lights_image_based . This defines image-based lights. Yeah, basically some numbers and a cubemap (which we can already express in X3D).

    * There is also PR with newer [
KHR_lights_environment](https://github.com/KhronosGroup/glTF/pull/1956).

What do we do in X3D?

* It would be best if lights from https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Khronos/KHR_lights_punctual would be compatible with existing X3D lights. This means that we can have (the same!) lights shining on both Phong `Material` shapes, and PBR `PhysicalMaterial` shapes. Don agrees that it's important that *the same* light nodes work for both light models.

* And `EnvironmentLight`, where light is specified as a cubemap, can be just another light type. Again, if it would work for both Phong `Material` shapes, and PBR `PhysicalMaterial` shapes -- this would be perfect.

# What to do with CommonSurfaceShader and Material?

We should extract some features from `CommonSurfaceShader` to add them to `Material` node. Like `diffuseTexture`, `specularTexture`, `emissiveTexture`. This way we upgrade `Material` node (and not introduce a new node like `CommonSurfaceShader`).

The presence of `Material` node still indicates Phong lighting model.

If an author wants to PBR, (s)he places a `PhysicalMaterial` inside the `Appearance.material` slot.

# What to do with the existing Appearance.texture field?

For backward compatibility, it should work, in an intuitive way. Once we add `PhysicalMaterial`, and extend `Material` as documented above, we can specify that: *Placing a node on `Appearance.texture` is only an alternative way of providing `Material.diffuseTexture` or `PhysicalMaterial.baseColorTexture`*.

What to do in case material has a texture (`Material.diffuseTexture` non-null, or `PhysicalMaterial.baseColorTexture` non-null), and `Appearance.texture` is non-null too? What should take precedence?

Andreas recommends: the material textures probably should take precedence if available. Michalis: Doesn't have an opinion, both possible choices seem OK for me, just make sure it's documented.

In the end, textures may be placed in:

1. in `PhysicalMaterial` fields (like `baseColorTexture`), if you use PBR
2. ‎in `Material` fields (like `diffuseTexture`), if you use non-PBR
3. ‎as shader attribute, as in X3D 3, like in `ComposedShader`, if you use custom shaders
4. in `Appearance.texture`, as an alternative for 1. or 2., providing backward-compatibility.

# Where to specify normalmaps?

* They need to be specified for both `Material` and `PhysicalMaterial`.

* Initial idea (rejected now): follow CGE `Appearance.normalMap`:

    * `Appearance.normalMap` field (like this [Castle Game Engine](https://castle-engine.io/) / [Castle Model Viewer](https://castle-engine.io/castle-model-viewer) extension: https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_bump_mapping ), SFNode that can hold an image,
    * `Appearance.normalTextureCoordinatesId`, SFInt32, default 0 (see the explanation above about `xxxTextureCoordinatesId` for why it is needed and how it can be used).

* New idea (current now): introduce X3DOneSidedMaterialNode with `normalMap` and `normalTextureCoordinatesId`.

    This satisfies more common reuse scenarios. When you reuse `Material` (with textures, like diffuse and specular) or `PhysicalMaterial` (with textures, like base texture) you typically want to reuse *all* related textures, including the normal map.

* And that's it. The rest of normalmap information from [CommonSurfaceShader](https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_common_surface_shader) does not seem needed -- `normalScale` can be always assumed (2,2,2), `normalBias` always (-1,-1,-1), `normalSpace` always `TANGENT`, `normalTextureChannelMask` always `rgb`. glTF assumes it too, and these seem an established standard now. (In case of requests, we can always add them in future X3D versions.)

* Note that glTF materials also place normalMap outside of the `pbrMetallicRoughness` block, since normalmap makes sense for any lighting model.

Note:

* `CommonSurfaceShader` allows to specify normalmaps, but it also exposes fields related only to Phong shading model. So it does not satisfy our needs. Moreover, we want to merge most of the `CommonSurfaceShader` with `Material`, so `CommonSurfaceShader` would not be added to the spec.

* The normalmaps have the same use for PBR, non-PBR (Phong) and in general are a concept not related to lighting model. The normal vectors describe "curvature" of the shape, feature useful for any lighting model, and normalmaps describe this "curvature" using a texture -- again, something useful for any lighting model.

# How does this relate to the existing X3D multi-texturing nodes?

In short: For backward-compatibility, the existing multi-texturing nodes (`MultiTextureCoordinate`, `MultiTextureTransform`, `MultiTexture`) can stay as it is.

Details:

The `MultiTextureCoordinate` and `MultiTextureTransform` nodes can and should stay. No discussion here. They are very useful for new materials. See the notes about the fields `xxxTextureCoordinatesId` above.

The `MultiTexture` node is more problematic. I deliberately rejected the idea to allow `MultiTexture` in all "texture slots" in `Material` and `PhysicalMaterial` (like `specularTexture`, `emissiveTexture`). Reasons:

* Some `MultiTexture` node features are not useful, and are just a burden to implement. E.g. `DOTPRODUCT3` and `ADDSIGNED2X` -- they seem to be an attempt to allow normalmaps, but using old-school concepts (following OpenGL fixed-function multi-texturing API), and not easily usable for authors (not synchronized with X3D lights). Instead of them, we propose a much simpler (to use, and to implement) way to define normalmaps by `X3DOneSidedMaterialNode.normalTexture`  (our new approach is inspired by what `CommonSurfaceShader`, glTF and Unity are doing).

* Some `MultiTexture` node features are poorly specified and inconsistently implemented (see my report on https://castle-engine.io/x3d_multi_texturing.php ). This situation didn't improve in years since it was reported, it seems neither specification authors nor browser implementors are interested in fixing this.

* Admittedly, some `MultiTexture` node features are useful. E.g. simply mixing 2 textures into a single diffuse color, choosing `REPLACE` or `MODULATE` mode. In the future maybe we can design a new node (like `TextureCombination`) or just cut down the `MultiTexture` features to a useful subset (e.g. `MultiTexture.mode` with only `REPLACE | ADD | MODULATE`, and remove `MultiTexture.function` and `MultiTexture.source`).

* For the above reasons, `MultiTexture` node presents a burden to implement in browsers.

* glTF and Unity3d materials do not offer such flexibility. A "texture slot" in their materials holds just one texture, not a "recipe" how to calculate a texture from others. They require using shaders to make other combinations.

* Allowing `MultiTexture` for new "texture slots in materials" would complicate the meaning of `xxxTextureChannel` fields. They would have to specify index of the _first_ texture in `MultiTexture` array.

* We don't close the door to allow `MultiTexture` in "texture slots in materials" in future X3D versions. Everything is designed such that we can later allow `MultiTexture` in material slots. Existing usages of `MultiTexture` (in `Appearance.texture`) are also guaranteed to work (see the spec below). This way we start with a simple specification, and have room to grow if necessary.

So: To preserve backward compatibility with X3D 3, we allow `MultiTexture`, but only for `Appearance.texture` or `PhysicalMaterial.baseTexture` or `Material.diffuseTexture`.

In this case `diffuseTextureChannel` does not matter, or can be treated as 0. The geometry `texCoord` should be treated following the X3D 3 multi-texturing specification, you will most likely want it to be a single node with `MultiTextureCoordinate` if the `Appearance.texture` is `MultiTexture`.

This provides compatibibility with X3D 3, where `MultiTexture` is used for `Appearance.texture`, which is in turn used for diffuse (see lighting equations).

_Rejected idea discussion_: To only preserve backward compatibility, we could allow `MultiTexture` only for the Phong lighting model... But it doesn't seem making things easier for implementors. (If you implement `MultiTexture` mixing, you may as well implement it for both PBR and non-PBR materials?)

_Rejected idea discussion_: I would *not* suggest to allow `MultiTexture` for other texture slots, like `specularTexture` (non-PBR) -- it would be a significant burden to implement.

_Independently of PBR and the ideas on this page_:

I would really like to see the X3D multi-texturing nodes fixed, see my report on https://castle-engine.io/x3d_multi_texturing.php .

And / or have some parts of multi-texturing nodes deprecated. For starters, I would propose to only keep modes `REPLACE`, `MODULATE`, `ADD` for `MultiTexture.mode`, and deprecate the rest. And I would propose to deprecate whole `MultiTexture.function` field.

# Not all geometry nodes have a texCoord field, is this a problem?

It's not a problem. At least, it's not a new problem -- it's a missing feature, but it's also missing in the current X3D 3.

More detailed answer:

Some geometry nodes do not have `texCoord` field. Primitives (`Box`, `Sphere`) do not have it. They could not accept explicit coordinates (like `TextureCoordinate`, `TextureCoordinate3D`, `TextureCoordinate4D`) anyway, since the topology of the resulting mesh (representing sphere or box) is something internally defined by each X3D browser. But they could accept implicit coordinates (like `TextureCoordinateGenerator`, or CGE `ProjectedTextureCoordinate`).

CGE has an extension that bridges this gap: https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_tex_coord . In the future, we may think to just define `texCoord` on all geometry nodes, and merely specify a limitation that *some nodes only accept implicit texture coordinates*.

# Obsolete: Textures in materials require access to (possibly) multiple texture coordinates on a mesh. Do we use MultiTextureCoordinate for it, or something else?

Idea A is to use the same approach as `CommonSurfaceShader` in InstantReality and CGE: define additional fields `SFInt32 xxxTextureCoordinateId` near each `SFNode xxxTexture` field. These fields would refer to an index of the texture coordinate within the `MultiTextureCoordinate` children.

Idea B is to define a `SFInt32 channel` field inside each texture coordinate node, and make geometry `texCoord` fields MFNode (they are SFNode now). Next, define additional fields `SFInt32 xxxTextureCoordinateChannel` near each `SFNode xxxTexture` field. These fields would refer to the texture coordinate within the geometry `texCoord` with matching `channel`.

Reasoning and arguments after each idea (A vs B):

- Using existing MultiTextureCoordinate/Transform (A) means less changes in the spec.

- Using existing MultiTextureCoordinate/Transform (A) means also less work for implementations. CGE and InstantReality already have `MultiTexture`, and `CommonSurfaceShader` that refers to `MultiTextureCoordinate` index. FreeWRL and BS Contact already have at least `MultiTexture` and `MultiTextureCoordinate`. As for X3DOM implementation, it would have to change either way -- it seems it supports neither `MultiTextureCoordinate/Transform` , nor does it support `channel`s in a way we need (with any number, and outside of `X3DTextureNode`).

    Of course, the needs of X3D authors have in general a priority over the "ease of implementation". If the new mechanism is just much better, then it should be done. So the "ease of implementation" isn't an argument with much weight, it is only an observation.

- Using channels (B) means that the order of TextureCoordinate nodes doesn't matter (nice!).

- Using channels means that one has to watch to never use the same channel on a single Shape (so we have another source of problem).

- In glTF you can also specify "TEXCOORD_0" two times (that would be equivalent to using "TextureCoordinate { channel 0 ... }" two times inside a single X3D Shape). It's obviously a bug in the model, and glTF spec implies it by saying that "primitive.attributes" is "A dictionary object, where each key corresponds to mesh attribute semantic..." .

    So glTF is in a similar situation as "channels idea".

- The question comes down to: Is it really much easier to

    (In B:)

    - add a new `TextureCoordinate` to geometry `texCoord`,
    - set `TextureCoordinate.channel` to 666,
    - refer to it by `Material.specularTextureCoordinateChannel = 666`

    as opposed to:

    (In A:)

    - if `texCoord` is now non-NULL but not `MultiTextureCoordinate`, then convert it to MultiTextureCoordinate` with a single child,
    - add a new `TextureCoordinate` to `MultiTextureCoordinate.texCoord`,
    - remember the `newIndex := MultiTextureCoordinate.count - 1`,
    - refer to it by `Material.specularTextureCoordinateIndex = newIndex`

    In the 2nd case, there may be a need to convert from a `TextureCoordinate` -> `MultiTextureCoordinate` with a single node. (CGE does it in 2 places in code already.)

    This would be more complicated if by default `diffuseTextureCoordinateIndex` was 0 (then sometimes you would need to add `TextureCoordinateGenerator { mode "BOUNDS" }` following CGE extension https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_tex_coord_bounds ). But actually by default `diffuseTextureCoordinateIndex` can be `-1`, and this problem doesn't exist.

- What about the backward compatibility, in particular the "hard case" when `Appearance.texture` contains `MultiTexture` and `texCoord` contains `MultiTextureCoordinate`? Both approaches make sense.

- What about future mapping from glTF `BufferGeometry`? Both approaches make sense. Inside `BufferGeometry`, we can have `bufferType="TEXCOORD_<number>"` or `bufferType="TEXCOORD" texCoordChannel/Id="<number>"`. Whether `<number>` is an index to MultiTextureCoordinate or channel id -- both approaches make sense.

- Changing `texCoord` from `SFNode` to `MFNode` "negatively affects" backward compatibility. I don't say "breaks backward compatibility", because most typical things (in both X3D classic and XML encoding) will still parse OK. But e.g.

    ```
    IndexedFaceSet {
      texCoord NULL
    }
    ```

    was previously allowed, now it's not.

    ROUTE from `IndexedFaceSet.texCoord` to some other SFNode will be broken. (texCoord is [in,out] in IndexedFaceSet).

    PROTO that declared `SFNode` field and used it for `texCoord` will no longer work.

- Changing `texCoord` from `SFNode` to `MFNode` negatively affects USE/DEF.

    You can share SFNode with DEF/USE.

    You cannot share MFNode list with DEF/USE (for this, one needs to wrap it in a node, like MultiTextureCoordinate node which is a trivial wrapper over MFNode with tex coords).

    So if we change texCoord to `MFNode`, it is harder to easily reuse a whole set of texture coordinates. E.g. when two geometry nodes want to share the same texture coordinates (which isn't a typical case, but it makes sense when they have equal topology, or when they only use `TextureCoordinateGenerator`).

    **This is important argument in favor of A.**

- Adding a `channel` makes things a little complicated in case someone used MultiTextureXxx nodes. You then have MFNode, than can contain as 1st node MultiTextureCoordinated, as 2nd node TextureCoordinate etc., like this:

    ```
    texCoord [
      MultiTextureCoordinate {
        texCoord [
          TextureCoordinate { .. }
          TextureCoordinate { .. }
        ]
      }
      TextureCoordinate { .. }
      TextureCoordinate { .. }
    ]
    ```

    This looks confusing (we have lists at 2 depths).

- Adding a `channel` (solution B) makes one case easier: If you would like to transform the default texture coordinates, it is (sometimes) easier. As an example, assume that you have this:

    ```
    Shape {
      appearance Apperarance {
        material Material {
          diffuseTexture ImageTexture { url "my-diffuse-texture.png" }
          specularTexture ImageTexture { url "my-specular-texture.png" }
          specularTextureChannel 0
        }
      }
      geometry IndexedFaceSet {
        coord ...
        coordIndex ...
        texCoord TextureCoordinate {
          texCoord ... # these texture coordinates will be used by my-specular-texture.png
          channel 0 # this line is only needed if we use solution B
        }
      }
    }
    ```

    Now you want to transform the texture coordinates of `my-diffuse-texture.png`. But these texture coordinates follow the default texture coordinate generation algorithm. In the approach *with* channels, you can do this:

    ```
    Shape {
      appearance Apperarance {
        material Material {
          diffuseTexture ImageTexture { url "my-diffuse-texture.png" }
          diffuseTextureChannel 1
          specularTexture ImageTexture { url "my-specular-texture.png" }
          specularTextureChannel 0
        }
        textureTransform TextureTransform {
          scale 10 10
          channel 1
        }
      }
      geometry IndexedFaceSet {
        coord ...
        coordIndex ...
        texCoord TextureCoordinate {
          texCoord ... # these texture coordinates will be used by my-specular-texture.png
          channel 0
        }
      }
    }
    ```

    So it was simple -- just add `diffuseTextureChannel 1` and a `TextureTransform` node that references channel 1. There is no `TextureCoordinate` referencing channel 1, so X3D browser knows it should use default coordinate generation.

    Without channels, it's a bit more difficult, since the number of `texCoord` and `textureTransform` items is designed to match. Using `diffuseTextureChannel 1` means that we expect `texCoord` to also have count 2, or we replicate the last texture coordinates. To solve this, you need to use [CGE BOUNDS2D extension (to explicitly request IndexedFaceSet coords following BOUNDS2D](https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_tex_coord_bounds), like this:

    ```
    Shape {
      appearance Apperarance {
        material Material {
          diffuseTexture ImageTexture { url "my-diffuse-texture.png" }
          diffuseTextureChannel 1
          specularTexture ImageTexture { url "my-specular-texture.png" }
          specularTextureChannel 0
        }
        textureTransform MultiTextureTransform {
          textureTransform [
            TextureTransform { } # identity transform, for my-specular-texture.png
            TextureTransform {
              scale 10 10
            }
          ]
        }
      }
      geometry IndexedFaceSet {
        coord ...
        coordIndex ...
        texCoord MultiTextureCoordinate [
          TextureCoordinate {
            texCoord ... # these texture coordinates will be used by my-specular-texture.png
          }
          TextureCoordinateGenerator {
            mode "BOUNDS2D" # texture coordinates for diffuse texture, following default IndexedFaceSet algorithm
        ]
      }
    }
    ```

# Obsolete: Additional clarifications what happens when there are too few entries for MultiTextureCoordinate/Transform

To make it clear:

* For the purpose of the `xxxTextureChannel` spec, a single `X3DTextureCoordinateNode` (not `MultiTextureCoordinate`) present inside geometry `texCoord` field is equivalent to placing this node as the only child of `MultiTextureCoordinate`.

* Similarly, for the purpose of the `xxxTextureChannel` spec, a single `X3DTextureTransformNode` (not `MultiTextureTransform`) present inside `Appearance.textureTrasform` field is equivalent to placing this node as the only child of `MultiTextureTransform`.

    Note that this differs from one `MultiTexture` node behavior in X3D 3.3 (which is a deprecated multi-texturing approach, see below). In case of `MultiTexture`, the X3D specification says that "_If using a MultiTexture node with a geometry node without a MultiTextureTransform node, identity matrices are assumed for all channels_". We deliberately do not place such limitation on `xxxTextureChannel` behavior, as it serves no purpose (it doesn't make things easier for X3D authors or browser implementors). Fixed it in the X3Dv4 spec by this sentence <i>If using a MultiTexture node without a MultiTextureTransform node, texture transformation for channel 0 (if defined) should be used for the 1st texture, and the remaining channels should have identity transformation.</i>

* If `xxxTextureChannel` is >= than the count of nodes inside `MultiTextureCoordinate.texCoord`, then the effect is exactly the same as if the last item on the `MultiTextureCoordinate.texCoord` list was replicated as many times as necessary. Moreover, if there is no "last item" (which means that there are no texture coordinates at all) then the _default texture mapping_ is used. The _default texture mapping_ is specified at each X3D geometry node specification (e.g. `IndexedFaceSet` adjusts the 2D texture to two largest bounding box axes).

* If `xxxTextureChannel` is >= than the count of nodes inside `MultiTextureTransform.textureTransform`, then the effect is exactly the same as if `MultiTextureTransform.textureTransform` list contained "identity transformations" at the end, as many times as necessary.

# Obsolete: Why not force the xxxTextureChannel to be >= 0?

**This is an old diiscussion. My current conclusion is: yes, force the xxxTextureChannel to be >= 0! The reason is at the end.**

Having -1 as a possibility (even a default) makes things safer when you add new textures.

Consider this definition:

```
Shape {
  appearance Appearance {
    material Material {
      diffuseTexture ImageTexture { url "my-diffuse.png" }
    }
  }
  geometry IndexedFaceSet {
    coord ...
    coordIndex ...
  }
}
```

What happens if you want to add an emissiveTexture now, with explicit texture coordinates? Thanks to the fact that `xxxTextureChannel` is by default -1, it is simple to do it without breaking the diffuse texture. Just add


```
Shape {
  appearance Appearance {
    material Material {
      diffuseTexture ImageTexture { url "my-diffuse.png" }
      emissiveTexture ImageTexture { url "my-diffuse.png" }
      emissiveTextureChannel 0
    }
  }
  geometry IndexedFaceSet {
    coord ...
    coordIndex ...
    texCoord TextureCoordinate { ... }
  }
}
```

If the `xxxTextureChannel` could not be -1, this would be more complicated. In such case, `xxxTextureChannel` equal 0 indicates "default texture mapping" but only if there are no coordinates specified. So you cannot specify "default texture mapping" explicitly. So you need to use CGE extension, and do this:

```
Shape {
  appearance Appearance {
    material Material {
      diffuseTexture ImageTexture { url "my-diffuse.png" }
      emissiveTexture ImageTexture { url "my-diffuse.png" }
      emissiveTextureChannel 1
    }
  }
  geometry IndexedFaceSet {
    coord ...
    coordIndex ...
    texCoord MultiTextureCoordinate {
      [
        TextureCoordinateGenerator { mode "BOUNDS" }
        TextureCoordinate { ... }
      ]
    }
  }
}
```

**Counter-argument, to force xxxTextureChannel >= 0**:

The drawback of allowing -1 is somewhat more work for the implementation. You need to track "does drawing this shape require default texture coordinates" (which is now dictated by `Material` fields, not only `Appearance.texture` and `texCoord` state) and create these coordinates if necessary (and pass to GPU).

Without this, browsers could just follow the logic "generate default coordinates if `texCoord` is empty, or it contains empty `MultiTextureCoordinate`", so decision was limited to geometry node. In the worst case, it meant generating useless coordinates (if `Appearance.texture` was `NULL`). This logic will not work now. If you have to decide about it (whether to generate default coordinates) without looking outside of geometry node, you should just generate them always. Again, in the worst case, you just generate useless coordinates.

This is important for browsers that use "proxy" methods, to internally display primitive shapes (like `Sphere`, `Cylinder` etc.) using a versatile `IndexedFaceSet`. When generating `IndexedFaceSet`, a decision must be made "do we generate default texture coordinates". This applies to CGE, and probably to FreeWRL, InstantReality, X3DOM... (I'm making conclusions from various things written on X3D mailing lists and X3D extensions. It seems many browsers implement "proxy" for primitives.)

# The new "mapping" field - a summary

( See also some previous points. This was a difficult decision with a few iterations along the way. )

`xxxTextureMapping` field determines the texture coordinates and texture transform for texture `xxxTexture`. It is a design pattern repeated many times within X3D v4 material nodes (`Material`, `PhysicalMaterial`, `UnlitMaterial`). It is described in my [pull request](https://github.com/Web3DConsortium/X3D/pull/8) in section "12.2.4 Choosing texture mapping in material nodes".

The counterpart of this field is `mapping` field in each `X3DSingleTextureCoordinate` and `X3DSingleTextureTransform`.

This section documents reason behind some decisions around it.

Note that corresponding `xxxTexture` is always a single texture (i.e. any texture but not `MultiTexture`). This allows to simplify both spec and implementations. The only way to use `MultiTexture` is to place it within `Appearance.texture`, which works as before, and the resulting milti-texture calculation is used in place of diffuse/base/emission (for various material nodes, respectively Material/PhysicalMaterial/UnlitMaterial). Note that such `MultiTexture` will also access information from geometry `texCoord` and `Appearance.texture` values, albeit in a different way. It will ignore excess coordinates/transformation, so it's possible both to share, or to avoid sharing (as necessary) the `xxxTextureMapping` coordinates/transformations with `MultiTexture` information.

Name: We chose the name `xxxTextureMapping`, because:
- `xxxTextureChannel` was misleading: "channel" in graphics often refers to red / green / blue / alpha channel, which is completely not related to the purpose of this field.
- `xxxTextureIndex` suggests consecutive integer indexes. Instead, we decided on unique string ids.
- `xxxTextureId` isn't clear enough. It's not the identifier of the texture, it's the identifier of texture coordinates/transform.
- `xxxTextureCoordinateId` is misleading, because it's not only about texture coordinates. It's also about texture transform.

We considered various ways to specify this mapping:

- A. (Michalis initial proposal) Use an index to MultiTextureCoordinate / MultiTextureTransform.

    Advantages:
    - least intrusive change in the spec.
    - You can still use DEF / USE to reuse entire `MultiTextureCoordinate` / `MultiTextureTransform` instances.

    Disadvantage: It's easy to mix things up, by adding/removing coordinates/transformations to/from `MultiTextureCoordinate` / `MultiTextureTransform`. All the indexes then change.

- B. (Andreas + Michalis idea at one point) Use a unique identifier for the coordinate / transformation, that must match between `xxxTextureMapping` and `mapping` is coordinate/transform node.

    Advantages:
    - Full flexibility,
    - Improves A: adding/removing coordinates/transformations no longer breaks all the indexes.
    - You can still use DEF / USE to reuse entire `MultiTextureCoordinate` / `MultiTextureTransform` instances.

- C. (Andreas + Michalis idea after B) Like B, but also make geometry.texCoord and Appearane.textureTransform MFNode.

    Advantage: `MultiTextureCoordinate` / `MultiTextureTransform` are not really needed, why not remove them?

    Disadvantage: (Reasons why Michalis rejected it) This idea breaks compatibility in a subtle way. (E.g. PROTO that exposed texCoord will no longer work, because type changes. While it seems like a small (rare) thing for authors, browsers would need to do intensive tricks to make both X3D 3 and 4 work.) Also, the case "what happens if I place `MultiTextureCoordinate` within `texCoord` becomes complicated then.

- D. (Don) Use DEF / USE mechanism for refences.

    Rejected, as then you cannot use multiple appearances with the same geometry, or multiple geometries with the same appearance. If we connect them by DEF / USE links, then the pair "geometry and appearance" becomes tangled. And the usecase of "multiple geometries with the same appearance or same material" is huge (it is natural, also when converting from various formats like glTF, Collada, Spine, and also leads to some natural rendering optimizations).

What does glTF do?
- It's like B but with identifier being integer (not string).
- And only 0, 1 allowed.
- See their texCoord field, that refers to attributes TEXCOORD_0, TEXCOORD_1 etc.
- Their texture transformations are attached to the texture slot, so any propossal X3D approach would be OK (see [KHR_texture_transform](https://github.com/KhronosGroup/glTF/pull/1015/files)).

Our current solution is B. New string field `mapping` in texture coord/transformations. Fields `xxxTextureMapping` at each `xxxTexture`.

# Why do we need new X3DOneSidedMaterialNode, cannot we add fields like emissiveXxx to X3DMaterialNode?

Because we have `TwoSidedMaterial`.

And, before you ask: _even removing `TwoSidedMaterial` from X3D 4.0 will not help_.

Because it would stay in all implementations. So simplifying specification by assuming "`X3DMaterialNode` is always one-sided" would be useless, as implementations would have to correct this to "`X3DMaterialNode` may be two-sided because we need to implement `TwoSidedMaterial` in X3D 3.x, and so we need to split it into `X3DOneSidedMaterialNode`".

So even if we would remove it, it's better to just have `X3DOneSidedMaterialNode` in the spec, to make it useful for implementors to follow in a straightfoward fashion. Otherwise every existing implementation would need to invent `X3DOneSidedMaterialNode` anyway.

In the future, when X3D 3 is in the past, **we will**

- remove `TwoSidedMaterial` from the spec
- merge `X3DMaterialNode` with `X3DOneSidedMaterialNode`

But for now, it seems it would cause more harm than good -- all implementations need to keep `TwoSidedMaterial`, and thus they need to have `X3DOneSidedMaterialNode`. Simplifying spec would just mean that all implementations must have a bit more complicated hierarchy than X3D 4.0 spec says.

# Should "transparency" field be present in the abstract material X3DOneSidedMaterialNode? Right now it is repeated in Material, PhysicalMaterial, UnlitMaterial. Why? E.g. emissiveColor is just present in X3DOneSidedMaterialNode?

Adding `transparency` to `X3DOneSidedMaterialNode` would prevent creating a material descendant that for some reason is "inherently always opaque". While I don't really see a point in such node now, for now I want to play it safe and not block such ideas.

In the future it may happen (i.e. we may indeed move `transparency` to `X3DOneSidedMaterialNode`), if noone will invent any interesting material use-case of "inherently always opaque".

# Can we relax the constraint of "same texture nodes in backMaterial"?

It is possible that a future X3D version will relax this constraint, to only require the same texture node types (not exactly the same texture nodes). For example, front and back will then be able to have a different <i>ImageTexture</i> nodes, with different 2D textures. Browsers can relax this constraint in their implementation already, if they find it reasonable.

I didn't wan to do this, because frankly I find the use-case of `backMaterial` very small (just like `separateBackColor` = `TRUE`). In simple words, I have never seen a real 3D model using this feature, or heard an X3D author requesting this feature. **No other model format (like glTF) or standard material (like Unity material)** provides such functionality (although it can be achieved through other methods, e.g. 2-pass rendering with backface cullling flipping which faces are visible in each pass).

So I do not want X3D implementations to spend time investing in this feature, until I hear clear message from authors "we need this!". If you want to send me such message, please do :) ([write to `x3d-public` maling list](http://web3d.org/mailman/listinfo/x3d-public_web3d.org)).

# Does it make sense that UnlitMaterial also has normalTexture?

Surprisingly, yes :)

- Geometry nodes already can provide `normal` field even for geometry shapes that use `UnlitMaterial` node, to provide per-vertex normal data. Consistently, they can also provide `normalTexture` to enhance this data using a texture. IOW, we generally don't use the type-system to prevent user from supplying normals data to unlit shapes.

- While the `UnlitMaterial` lighting calculation doesn't use normals (as it doesn't look at light sources at all), but `TextureCoordinateGenerator` with some modes (`CAMERASPACENORMAL`, `CAMERASPACEREFLECTIONVECTOR`) can use them.

The spec has clear hint for implementations when can they ignore this normal data for unlit materials.

# Why is ambientParameter multiplied by diffuseColor, not diffuseParameter?

Because that's simpler to implement, and I could not find a good reason to want the more complicated solution.

Right now `Material` spec says (and lighting equations confirm) to do:

```
ambientParameter = ambientIntensity * textureSample(ambientTexture).rgb * diffuseColor
```

We could instead have

```
ambientParameter = ambientIntensity * textureSample(ambientTexture).rgb * diffuseParameter
```

where `diffuseParameter` is usually `diffuseColor * textureSample(diffuseTexture).rgb`, but it gets more complicated when `Appearance.texture ` is used and it may be `MultiTexture`.

Early versions of the PBR work used diffuseParameter with this text:

```
Optimization note: The <i>ambientIntensity</i> is multiplied with the <i>diffuseColor</i>,
following the lighting equations. Both of these factors can be affected
by textures. This means that the final equation for <i>ambient</i> term
in the Phong lighting model is (in pseudo-code similar to a shader-language):</p>

<pre>vec3(ambientIntensity) * ambientTexture.rgb * diffuseColor * diffuseTexture.rgb</pre>

<p>An obvious optimization in the shader implementation is to calculate
<code>diffuse = diffuseColor * diffuseTexture.rgb</code> once,
before the rest of the lighting equation, then calculate
<code>ambient = ambientIntensity * ambientTexture.rgb * diffuse</code>.
This way you avoid sampling the <i>diffuseTexture</i> twice.
```

Now we don't need this :)

# Is the equation to apply occlusion correct?

My X3D 4.0 specification text says to apply occlusion to the lighting contribution, but excluding `emissiveParameter` (so `emissiveColor` / `emissiveTexture` are not affected by `occlusionTexture`). IOW we have:

```
fragmentColor = applyFog(emissiveParameter + occlusion(sumOverAllLights(lightContribution_i)))
```

(for both Phong and physical model). Where

```
occlusion(color) = lerp(occlusionStrength, color, color * textureSample(occlusionTexture).r
```

This approach seems reasonable:

- Because "ambient occlusion texture" represents areas where light doesn't reach. If emission is defined as "self lighting" then it should not be affected by "ambient occlusion texture", since the object itself is emitting light, so it is not obscured by itself. So it seems reasonable to me (Michalis).

- This is consistent with X3DOM too: https://github.com/x3dom/x3dom/blob/810d5cd36f766bd9161f79881cab24dc6771aba5/src/shader/ShaderDynamic.js#L1178 .

However, doubts occurred because:

- glTF sample implementation multiplies them all, https://github.com/KhronosGroup/glTF-Sample-Viewer/blob/master/src/shaders/pbr.frag#L650 . Is it just a bug there?

- There is a number of comments about it on glTF issues, but I could not find a clear and precise text _what should a valid glTF implementation do_?

    See
    * https://github.com/KhronosGroup/glTF/pull/1826
    * https://github.com/KhronosGroup/glTF/issues/915
    * https://github.com/KhronosGroup/glTF-Sample-Viewer/issues/138

    See https://user-images.githubusercontent.com/1848368/48957664-d95afe80-ef0e-11e8-9441-d8c7f19bba79.jpg

    See Blender exporter notes
    * https://github.com/KhronosGroup/glTF-Blender-IO/issues/955
    * https://docs.blender.org/manual/en/2.80/addons/io_scene_gltf2.html#baked-ambient-occlusion

I made a demo to test it, in https://github.com/castle-engine/demo-models/tree/master/gltf/occlusion_texture . However results are inconclusive:

* http://github.khronos.org/glTF-Sample-Viewer/ scales also emission (OK, this the sample viewer code linked above -- which I suspect is just a bug)
* https://gltf-viewer.donmccurdy.com/ doesn't support occlusion texture (displays only normal lighting + emissive)
* https://3d-global.ux3d.io/ doesn't support emissive (displays only normal lighting * occlusion)

TODO: Just ask gltf-Sample-Viewer authors whether this is a bug or not.

# Can we make texture "mapping" using DEF / USE?

**The full version of the question goes like this:**

The "mapping" field is a unique identifier (within a particular `Shape`). That is: `XxxMaterial.xxxTextureMappping` value (string) has to match some value of `TextureCoordinate.mapping` or `TextureTransform.mapping`. This mechanism is necessary because various textures (diffuse, specular, normal, etc.) may use *different* texture coordinates, or they may *share the same texture coordinates*. Both cases ("different tex coords" or "sharing the same tex coords") are actually possible and sensible in real-world applications, e.g. you can design such situations in Blender (and probably any other 3D authoring software). So the X3D design must account for both of them.

This is a non-trivial example of using mapping (X3D classic encoding):

**Example A (single shape). ([Ready version in x3d-tests/pbr/enhanced_phong_material/mapping_single_shape.x3dv](https://github.com/michaliskambi/x3d-tests/blob/master/pbr/enhanced_phong_material/mapping_single_shape.x3dv))**

```
Shape {
  appearance DEF MyAppearance Appearance {
    material DEF MyMaterial Material {
      diffuseTexture ImageTexture { url "diffuse.png" }
      diffuseTextureMapping "diffuse-and-normal-mapping"
      normalTexture ImageTexture { url "normal-map.png" }
      normalTextureMapping "diffuse-and-normal-mapping"
      specularTexture ImageTexture { url "specular.png" }
      specularTextureMapping "specular-mapping"
    }
    textureTransform MultiTextureTransform {
      textureTransform [
        TextureTransform {
          mapping "diffuse-and-normal-mapping"
          translation 0.5 0.5
        }
        TextureTransform {
          mapping "specular-mapping"
          translation 0.1 0.1
        }
      ]
    }
  }
  geometry DEF MyMesh IndexedFaceSet {
    coordIndex [ 0 1 2 3 ]
    coord Coordinate {
      point [
        0 0 0,
        1 0 0,
        1 1 0,
        0 1 0,
      ]
    }
    texCoord MultiTextureCoordinate {
      texCoord [
        TextureCoordinate {
          mapping "diffuse-and-normal-mapping"
          point [
            0 0,
            4 0,
            4 4,
            0 4,
          ]
        }
        TextureCoordinate {
          mapping "specular-mapping"
          point [
            0.1 0,
            40 0,
            4 40,
            0 4,
          ]
        }
      ]
    }
  }
}
```

Note that the example above is deliberately kind of complicated :) In simple cases, when you have only one set of texture coordinates, there's no need to use "mapping" at all, it can stay at default (empty) value and it will *just work*. That is, when `TextureCoordinate.mapping` is empty, and all "xxxTextureMapping" stay empty.

So I needed a bit complicated example to actually show the case when using "mapping" is really needed.

So the question is "can we make texture mapping using DEF / USE"? Since the DEF / USE is an existing mechanism in X3D to provide a functionality of "unique identifiers for nodes".

The answer:

**Because that would make reusing (by DEF / USE) of material nodes (any XxxMaterial) or reusing (by DEF / USE) of Appearance or reusing (by DEF / USE) geometries impossible.**

The primary point of using "mapping" is that you can later use the same material (some `XxxMaterial` node) or `Apperance` with different geometry nodes. That is, the following constructions are possible, thanks to the fact that "mapping" matches nodes but without DEF / USE mechanism:

**Example B (like example A + adds another shape reusing `Appearance`). ([Ready version in x3d-tests/pbr/enhanced_phong_material/mapping_second_shape_reusing_appearance.x3dv](https://github.com/michaliskambi/x3d-tests/blob/master/pbr/enhanced_phong_material/mapping_second_shape_reusing_appearance.x3dv))**

```
# First, define one shape that defines also MyAppearance, see above.

# Then define another shape using MyAppearance.
Shape {
  appearance USE MyAppearance
  geometry IndexedFaceSet { # some different mesh
    coordIndex [ 0 1 2 3 4 5 .... ]
    coord Coordinate {
      point [
        ....
      ]
    }
    texCoord MultiTextureCoordinate {
      texCoord [
        TextureCoordinate {
          mapping "diffuse-and-normal-mapping"
          point [
            ...
          ]
        }
        TextureCoordinate {
          mapping "specular-mapping"
          point [
            ....
          ]
        }
      ]
    }
  }
}
```

Another possibility is to reuse Material:

**Example C (like example A + adds another shape reusing `Material`). ([Ready version in x3d-tests/pbr/enhanced_phong_material/mapping_second_shape_reusing_material.x3dv](https://github.com/michaliskambi/x3d-tests/blob/master/pbr/enhanced_phong_material/mapping_second_shape_reusing_material.x3dv))**

```
# First, define one shape that defines also MyAppearance and MyMaterial, see above.

# Then define another shape using MyMaterial.
Shape {
  appearance Appearance {
    material USE MyMaterial
    textureTransform MultiTextureTransform {
      textureTransform [
        TextureTransform {
          mapping "diffuse-and-normal-mapping"
          translation 0 0
        }
        TextureTransform {
          mapping "specular-mapping"
          scale 2 2
        }
      ]
    }
  }
  geometry IndexedFaceSet { # some different mesh
    coordIndex [ 0 1 2 3 4 5 .... ]
    coord Coordinate {
      point [
        ....
      ]
    }
    texCoord MultiTextureCoordinate {
      texCoord [
        TextureCoordinate {
          mapping "diffuse-and-normal-mapping"
          point [
            ...
          ]
        }
        TextureCoordinate {
          mapping "specular-mapping"
          point [
            ....
          ]
        }
      ]
    }
  }
}
```

This kind of "reuse", when a single material and/or appearance are used multiple times, are an important real-life use-case. All 3D authoring software, like Blender or 3ds Max or Maya, or standards like glTF and Collada, allow to define a "library" of material/appearances and then use the same material/appearance for multiple geometry nodes. So it is important this reuse. Having "mapping" as SFString makes it possible, this way in each different `Shape`, the mapping is resolved to different texture coordinates/transformations.

Looking more general, the `geometry` and `appearance` should be independent (one should not link to another by DEF / USE). Otherwise, it would not make sense to put them as siblings inside `Shape`, because if one of them can link to another, then effectively one of them determines another. Other formats (like glTF) and software (like Blender) also keep this separation: materials are one thing, vertex data is another thing, and they only "connect" by established attributes (per-vertex values) names. E.g. attribute "TEX_COORD00" or "TEX_COORD01" in glTF.

This means that also reusing mesh, but with different appearance, works:

**Example D (like example A + adds another shape reusing `IndexedFaceSet`). ([Ready version in x3d-tests/pbr/enhanced_phong_material/mapping_second_shape_reusing_geometry.x3dv](https://github.com/michaliskambi/x3d-tests/blob/master/pbr/enhanced_phong_material/mapping_second_shape_reusing_geometry.x3dv))**

```
# First, define one shape that defines also MyMesh, see above.

# Then define another shape using MyMesh.
Shape {
  appearance Appearance {
    material Material {
      diffuseTexture ImageTexture { url "new-diffuse.png" }
      diffuseTextureMapping "diffuse-and-normal-mapping"
      normalTexture ImageTexture { url "new-normal-map.png" }
      normalTextureMapping "diffuse-and-normal-mapping"
      specularTexture ImageTexture { url "new-specular.png" }
      specularTextureMapping "specular-mapping"
    }
  }
  geometry USE MyMesh
}
```

**As a counter-example (to see that it really doesn't work), let us TRY to make mapping using DEF / USE.**

Attempt first, that fails:

**Example E**

```
Shape {
  geometry IndexedFaceSet {
    coordIndex [ ... ]
    coord Coordinate {
      point [ ... ]
    }
    texCoord MultiTextureCoordinate {
      texCoord [
        DEF Coord1 TextureCoordinate {
          point [ ... ]
        }
        DEF Coord2 TextureCoordinate {
          point [ ... ]
        }
      ]
    }
  }
  appearance DEF MyAppearance Appearance {
    material DEF MyMaterial Material {
      diffuseTexture ImageTexture { url "diffuse.png" }
      diffuseTextureMapping USE Coord1
      normalTexture ImageTexture { url "normal-map.png" }
      normalTextureMapping USE Coord1
      specularTexture ImageTexture { url "specular.png" }
      specularTextureMapping USE Coord2
    }
    # PROBLEM 1 (smaller): This does not work.
    # This problem is solvable by additional xxxTextureTransformMapping, so it's not a big problem.
    # textureTransform MultiTextureTransform {
    #   textureTransform [
    #     DEF TexTransform1 TextureTransform {
    #       translation 0.5 0.5
    #     }
    #     DEF TexTransform2 TextureTransform {
    #       translation 0.1 0.1
    #     }
    #   ]
    # }
  }
}

# PROBLEM 2 (bigger): This does not work.
# Your MyMaterial links to coordinates specific to mesh above,
# and each mesh typically needs different tex coords.
# So you just cannot reuse MyMaterial with a different mesh.
Shape {
  geometry IndexedFaceSet {
    coordIndex [ ... ]
    coord Coordinate {
      point [ ... ]
    }
    texCoord MultiTextureCoordinate {
      texCoord [
        DEF NewCoord1 TextureCoordinate {
          mapping "diffuse-and-normal-mapping"
          point [ ... ]
        }
        DEF NewCoord2 TextureCoordinate {
          mapping "specular-mapping"
          point [ ... ]
        }
      ]
    }
  }
  appearance Appearance {
    material USE MyMaterial
  }
}

```

Attempt second, that also fails:

**Example F**

```
Shape {
  appearance DEF MyAppearance Appearance {
    material DEF MyMaterial Material {
      diffuseTexture DEF DiffuseTex ImageTexture { url "diffuse.png" }
      normalTexture DEF NormalMapTex ImageTexture { url "normal-map.png" }
      specularTexture DEF SpecularTex ImageTexture { url "specular.png" }
    }
    textureTransform MultiTextureTransform {
      textureTransform [
        TextureTransform {
          mapping [ USE DiffuseTex, DEF NormalMapTex ]
          translation 0.5 0.5
        }
        TextureTransform {
          mapping [ USE SpecularTex ]
          translation 0.1 0.1
        }
      ]
    }
  }
  geometry DEF MyMesh IndexedFaceSet {
    coordIndex [ ... ]
    coord Coordinate {
      point [ ... ]
    }
    texCoord MultiTextureCoordinate {
      texCoord [
        TextureCoordinate {
          mapping [ USE DiffuseTex, DEF NormalMapTex ]
          point [ ... ]
        }
        TextureCoordinate {
          mapping [ USE SpecularTex ]
          point [ ... ]
        }
      ]
    }
  }
}

# PROBLEM: This does not work.
# Since now DEF / USE point from geometry -> material, you cannot reuse mesh with different material.
Shape {
  appearance Appearance {
    material Material {
      diffuseTexture DEF NewDiffuseTex ImageTexture { url "new-diffuse.png" }
      normalTexture DEF NewNormalMapTex ImageTexture { url "new-normal-map.png" }
      specularTexture DEF NewSpecularTex ImageTexture { url "new-specular.png" }
    }
    textureTransform MultiTextureTransform {
      textureTransform [
        TextureTransform {
          mapping [ USE NewDiffuseTex, DEF NewNormalMapTex ]
          translation 0.5 0.5
        }
        TextureTransform {
          mapping [ USE NewSpecularTex ]
          translation 0.1 0.1
        }
      ]
    }
  }
  geometry USE MyMesh
}
```


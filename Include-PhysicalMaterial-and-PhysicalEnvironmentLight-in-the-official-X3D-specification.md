* [What is Physically-based Rendering?](#what-is-physically-based-rendering)
* [Useful resources to learn about PBR](#useful-resources-to-learn-about-pbr)
  * [Paper presenting PBR in X3D](#paper-presenting-pbr-in-x3d)
  * [If you don't have time to read all the above references, then read only this](#if-you-dont-have-time-to-read-all-the-above-references-then-read-only-this)
* [Exact proposal for X3D 4.x (4.0? 4.1?)](#exact-proposal-for-x3d-4x-40-41)
  * [What to do with CommonSurfaceShader and Material?](#what-to-do-with-commonsurfaceshader-and-material)
  * [What to do with the existing Appearance.texture field?](#what-to-do-with-the-existing-appearancetexture-field)
  * [Where to specify normalmaps?](#where-to-specify-normalmaps)
  * [How does this relate to the existing X3D multi-texturing nodes?](#how-does-this-relate-to-the-existing-x3d-multi-texturing-nodes)
* [Why do we want it?](#why-do-we-want-it)
* [Compatibility](#compatibility)
* [Is this critical to include in X3D?](#is-this-critical-to-include-in-x3d)
* [Personal summary (Michalis)](#personal-summary-michalis)
* [How does this affect my other proposals?](#how-does-this-affect-my-other-proposals)
* [Metallic-roughness or specular-glossiness workflow?](#metallic-roughness-or-specular-glossiness-workflow)

# What is Physically-based Rendering?

It's a different lighting model. It uses terms like "albedo" (or, equivalent, "baseColor"), "metallic", "roughness". 

In comparison, the current (non-PBR) Phong lighting model uses terms like "diffuse" and "specular". There is no simple 1-1 correspondence between these two lighting models. There is no automatic conversion possible -- equations are just different, neither is a generalization of the other.

# Useful resources to learn about PBR 

* https://www.marmoset.co/posts/basic-theory-of-physically-based-rendering/
* https://www.marmoset.co/posts/physically-based-rendering-and-you-can-too/
* glTF 2.0 materials use PBR:
    * https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#materials
    * https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#appendix-b-brdf-implementation
* Unity3d:
    * http://blog.teamtreehouse.com/beginners-guide-physically-based-rendering-unity
    * https://blogs.unity3d.com/2015/02/18/working-with-physically-based-shading-a-practical-approach/
    * https://docs.unity3d.com/Manual/StandardShaderMaterialCharts.html
* Unreal Engine: https://docs.unrealengine.com/en-us/Engine/Rendering/Materials/PhysicallyBased
* Sketchfab: https://help.sketchfab.com/hc/en-us/articles/204429595-Materials-PBR-
* Note that PBR is not a precise standard ( https://en.wikipedia.org/wiki/Physically_based_rendering ). If you're looking for a precise, mathematical equations about PBR, then just look at glTF 2.0 specification (above) or X3D proposal (below). And remember that other PBR implementations (Unity, Unreal) will use similar but not necessarily exactly the same terms.
* Links from x3d-public mailing list:
    * Mail from Leonard Daly to x3d-public about glTF materials, linking to even more useful resources: http://web3d.org/pipermail/x3d-public_web3d.org/2017-September/007470.html
    * Mails from Andreas Plesch about gltf and x3d: http://web3d.org/pipermail/x3d-public_web3d.org/2017-December/007921.html , http://web3d.org/pipermail/x3d-public_web3d.org/2017-December/007926.html

## Paper presenting PBR in X3D

In the context of X3D, this paper proposes new X3D nodes `PhysicalMaterial` and `PhysicalEnvironmentLight`:  _"A unified GLTF/X3D extension to bring physically-based rendering to the web"_ (by Timo Sturm, Miguel Sousa, Maik Thöner, Max Limper) from the Web3D 2016 conference.

* https://dl.acm.org/citation.cfm?id=2945293
* https://instantuv.org/wp-content/uploads/2017/03/pbr2016.pdf
* The paper presents extensions to X3D and glTF 1.0.
* Andreas Plesch posted the most relevant excerpt from the above paper (and added useful links about implementation): http://web3d.org/pipermail/x3d-public_web3d.org/2017-December/007892.html .

## If you don't have time to read all the above references, then read only this

* What is PBR: https://www.marmoset.co/posts/basic-theory-of-physically-based-rendering/ (and for nice examples what all these terms mean in practice, also https://www.marmoset.co/posts/physically-based-rendering-and-you-can-too/ )
* A concise summary how PBR could look like in X3D: http://web3d.org/pipermail/x3d-public_web3d.org/2017-December/007892.html

# Exact proposal for X3D 4.x (4.0? 4.1?)

**Summary: Let's include in X3D the nodes `PhysicalMaterial` and `PhysicalEnvironmentLight` presented in the paper [A unified GLTF/X3D extension to bring physically-based rendering to the web](https://instantuv.org/wp-content/uploads/2017/03/pbr2016.pdf). After adjusting them to follow as-closely-as-possible what is currently accepted in the glTF 2.0 standard.**

Some details (changes from the paper) settled in our talk with Andreas Plesch on x3d-public (thank you!):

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
    * Are we sure we want 3 normalXxx fields inside PhysicalMaterial, not Appearance.material? 
    * Are we sure we want `normalSpace`, `normalBias` at all?

* Note that all `xxxTexture` fields require also `xxxTextureCoordinatesId` in X3D (default 0), to be able to associate them with texture coordinates in geometry "texCoord" field (like `IndexedFaceSet.texCoord`). This convention is already used by [CommonSurfaceShader](https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_common_surface_shader). This way: 
    1. Authors can use `MultiTextureCoordinate` there, to provide multiple texture coordinates for a mesh. 
    2. Authors can share texture coordinates. E.g. if the normalmap has the same texture coordinates as diffuse texture (very common), then just leave `normalTextureCoordinatesId` = 0 and `diffuseTextureCoordinatesId` = 0.

## What to do with CommonSurfaceShader and Material?

We should extract some features from `CommonSurfaceShader` to add them to `Material` node. Like `diffuseTexture`, `specularTexture`, `emissiveTexture`. This way we upgrade `Material` node (and not introduce a new node like `CommonSurfaceShader`). 

The presence of `Material` node still indicates Phong lighting model.

If an author wants to PBR, (s)he places a `PhysicalMaterial` inside the `Appearance.material` slot.

## What to do with the existing Appearance.texture field?

For backward compatibility, it should work, in an intuitive way. Once we add `PhysicalMaterial`, and extend `Material` as documented above, we can specify that: *Placing a node on `Appearance.texture` is only an alternative way of providing `Material.diffuseTexture` or `PhysicalMaterial.baseColorTexture`*.

What to do in case material has a texture (`Material.diffuseTexture` non-null, or `PhysicalMaterial.baseColorTexture` non-null), and `Appearance.texture` is non-null too? What should take precedence?

Andreas recommends: the material textures probably should take precedence if available. Michalis: Doesn't have an opinion, both possible choices seem OK for me, just make sure it's documented.

In the end, textures may be placed in:

1. in `PhysicalMaterial` fields (like `baseColorTexture`), if you use PBR
2. ‎in `Material` fields (like `diffuseTexture`), if you use non-PBR
3. ‎as shader attribute, as in X3D 3, like in `ComposedShader`, if you use custom shaders
4. in `Appearance.texture`, as an alternative for 1. or 2., providing backward-compatibility.

## Where to specify normalmaps?

Michalis is leaning toward a simple solution right now:

* `Appearance.normalMap` field (like this view3dscene/Castle Game Engine extension: https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_bump_mapping ), SFNode that can hold an image,
* `Appearance.normalTextureCoordinatesId`, SFInt32, default 0 (see the explanation above about `xxxTextureCoordinatesId` for why it is needed and how it can be used).
* And that's it. The rest of normalmap information from [CommonSurfaceShader](https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_common_surface_shader) does not seem needed -- `normalScale` can be always assumed (2,2,2), `normalBias` always (-1,-1,-1), `normalSpace` always `TANGENT`, `normalTextureChannelMask` always `rgb`. glTF assumes it too, and these seem an established standard now. (In case of requests, we can always add them in future X3D versions.)

Note:

* `CommonSurfaceShader` allows to specify normalmaps, but it also exposes fields related only to Phong shading model. So it does not satisfy our needs. Moreover, we want to merge most of the `CommonSurfaceShader` with `Material`, so `CommonSurfaceShader` would not be added to the spec.
* The normalmaps have the same use for PBR, non-PBR (Phong) and in general are a concept not related to lighting model. The normal vectors describe "curvature" of the shape, feature useful for any lighting model, and normalmaps describe this "curvature" using a texture -- again, something useful for any lighting model.

## How does this relate to the existing X3D multi-texturing nodes?

In short: For backward-compatibility, the existing multi-texturing nodes (`MultiTextureCoordinate`, `MultiTextureTransform`, `MultiTexture`) can stay as it is.

Details:

The `MultiTextureCoordinate` and `MultiTextureTransform` nodes can and should stay. No discussion here. They are very useful for new materials. See the notes about the fields `xxxTextureCoordinatesId` above.

The `MultiTexture` node is more problematic.

 * Some of `MultiTexture` node features are not really useful. E.g. `DOTPRODUCT3` and `ADDSIGNED2X` -- they seem to be an attempt to allow normalmaps, but using old-school concepts (following OpenGL fixed-function multi-texturing API), and not easily usable for authors (not synchronized with X3D lights). Instead of them, we propose a simpler (simpler to use, and simpler to implement) way to define normalmaps in previous sections (our proposition is inspired by `CommonSurfaceShader` and glTF too).
 * Some of `MultiTexture` node features are poorly specified and inconsistently implemented (see my report on https://castle-engine.io/x3d_multi_texturing.php ). 
 * That said, some of `MultiTexture` node features are useful: Mixing 2 textures into a single diffuse color. Or choosing `REPLACE` or `MODULATE` mode. 
 * But `MultiTexture` node presents a burden to implement. E.g. glTF or Unity3d materials do not offer such flexibility, as far as I know. (Instead, they require using custom shaders to achieve such things.)

Therefore: To preserve backward compatibility with X3D 3, we have to allow `MultiTexture` for `Appearance.texture` or `PhysicalMaterial.baseColorTexture` or `Material.diffuseTexture`.

This provides compatibibility with X3D 3, where `MultiTexture` is used for `Appearance.texture`, which is in turn used for diffuse (see lighting equations).

_Rejected idea discussion_: To only preserve backward compatibility, we could allow `MultiTexture` only for the Phong lighting model... But it seems an unnecessary complication to the spec, and not really making things easier for implementors. (If you implement `MultiTexture` mixing, you may as well implement it for both PBR and non-PBR materials?)

_Rejected idea discussion_: I would *not* suggest to allow `MultiTexture` for other texture slots, like `specularTexture` (non-PBR) -- it would be a significant burden to implement.

_Independently of PBR and the ideas on this page_:

I would really like to see the X3D multi-texturing nodes fixed, see my report on https://castle-engine.io/x3d_multi_texturing.php .

And / or have some parts of multi-texturing nodes deprecated. For starters, I would propose to only keep modes `REPLACE`, `MODULATE`, `ADD` for `MultiTexture.mode`, and deprecate the rest. And I would propose to deprecate whole `MultiTexture.function` field. 

# Why do we want it?

* Looks better.
    * Because it is more physically-accurate (although the mere usage of PBR equations doesn't make you physically-accurate, you still have to choose correct parameters for everything).
    * Because "everything is shiny", which means that things have more realistic (and interesting) reflections. Typically, you need for this environment textures (cubemaps), which in the simplest case could be `ImageCubeMapTexture` (although of course could be also `GeneratedCubeMapTexture`, if you want dynamic environment).

* Is a standard:
    * In glTF 2.
    * In Unity3d 5. 
    * In Unreal Engine 4.

* It can be easily used in other software too:
    * Blender (although defaults still present Phong lighting model).

# Compatibility

If we don't want to break backward compatibility, then the old `Material` node must still be kept in X3D specification, along with it's lighting equations. Using `PhysicalMaterial` instead of `Material` is just an option for new models. So `Apperance.material` is either `Material` or `PhysicalMaterial`.

It's not that weird having both PBR and non-PBR lighting models possible.

Unity3d has it too. Unity3d 5 still offers old (non-PBR) materials from Unity3d <= 4. It also does *not* convert non-PBR materials to PBR when importing a project (as there's no perfect conversion).

# Is this critical to include in X3D?

Yes and no...

It is standard in some popular technologies (glTF, and at least two big proprietary game engines) nowadays.

That said, the old lighting model also still works, and is successfully used in existing applications (including games).

* For applications that don't strive to have maximum realism, PBR is not really critical.
* Unity3d 5 still offers old (non-PBR) materials from Unity3d <= 4. It also does *not* convert non-PBR materials to PBR when importing a project (as there's no perfect conversion). So the projects started in Unity 4 still use non-PBR materials, even if opened in Unity 5, unless you manually update all the materials (adjusting parameters) -- which is generally a substantial work for the graphic artist.

# Personal summary (Michalis)

* The old model (non-PBR) must be kept anyway. It is normal to have both non-PBR and PBR possible.

    I do not think that X3D 4.x can break backward-compatibility, like glTF 2.0 did. We have more history, more data to preserve.

    So we should do it like Unity: new models can use PBR (but do not have to). Existing models keep using non-PBR if you don't manually update them.

* The new model (PBR) is well-researched and specified. We have glTF spec, we have spec how to do it in X3D.

The new model (PBR) is the way of the future, but I think no-one will stop using X3D because it has non-PBR materials as of today (early 2018). **As long as we will make it clear that we plan to incorporate `PhysicalMaterial` in the near future.** I'm fine with deferring it for X3D 4.1 (not doing it for X3D 4.0), if we officially acknowledge that we want it in 4.1, and we have a proposition how it could look like: _"We plan to include `PhysicalMaterial` in X3D 4.1. In the meantime, this is how it will probably look like: "_ ... and point people to the paper [A unified GLTF/X3D extension to bring physically-based rendering to the web](https://instantuv.org/wp-content/uploads/2017/03/pbr2016.pdf) (or maybe to this wiki page -- I'm trying to document here consensus reached on x3d-public).

This is sensible because:

* X3D 4.0 is taking time to be released. Let's not burden it more than necessary.
* X3D 4.0 may include glTF support for meshes. It seems reasonable to integrate X3D with glTF incrementally: 
    * X3D 4.0 allows to use glTF for meshes (using `ExternalGeometry`, like X3DOM is already doing). 
    * X3D 4.1 allows to use glTF for lighting too (using `Inline`). 
    * This allows existing X3D implementors to also incrementally integrate with glTF.

# How does this affect my other proposals?

* The need for `CommonSurfaceShader` (see [[Include CommonSurfaceShader in the official X3D specification]]) is no longer critical. (Assuming that we want to encourage everyone to switch to PBR eventually, like glTF does.) Many features of `CommonSurfaceShader` extend the Phong lighting model, and have no use for PBR model.

    But note that some features of `CommonSurfaceShader` are useful for all lighting models: normalmaps, displacement maps. PBR still benefits from normalmaps, just like Phong lighting model. So we should "extract" these features and allow them in some new way (outside of `CommonSurfaceShader`, outside of `Material`, outside of `PhysicalMaterial`).

    So, 

    1. Including PBR in the specification does mean that incorporating `CommonSurfaceShader` is less critical, as `CommonSurfaceShader` is only an "upgraded non-PBR material". `PhysicalMaterial` already does incorporate mechanism to parametrize everything using textures (`albedoFactor`, `albedoMap`).

    2. But we need to invent a way to add normalmaps (and maybe displacement maps) for `PhysicalMaterial`, as the need for normalmaps is the same for old and new (non-PBR and PBR) lighting models. X3D standard currently does not allow to reliably provide normalmaps (without writing your own shaders), which is a pity -- normalmaps are an absolute norm in modern 3D content creation. `CommonSurfaceShader` was a solution for this, but only in case of non-PBR. If we want to include normalmaps for both non-PBR and PBR, we need to design a new solution for this. For starters, I propose a new simple field on Appearance like `Appearance.normalMap`, like this view3dscene/Castle Game Engine extension: https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_bump_mapping 

* The need to [[Make RGB and grayscale textures treatment consistent]] remains. 

    1. Although the problem described there (inconsistent RGB and grayscale texture treatment) applies only to the old lighting model, it still remains, since the old lighting model stays. Existing browsers treat it inconsistently, let's make it consistent in X3D 4.0.

   2. Of course, let's not repeat the same mistake when designing PBR model. Let's make RGB and grayscale texture treatment consistent, from the start, in PBR workflow. If we just use the same equations as glTF, we'll be fine.

# Metallic-roughness or specular-glossiness workflow?

There are actually two ways to express PBR parameters, the

1. metallic-roughness
2. specular-glossiness

The 2nd version (specular-glossiness) has parameters that resemble the Phong model a bit more, and *may* be easier to upgrade (so Phong lighting model -> PBR with specular-glossiness parameters). But it seems that it  only means "easier to upgrade for a graphic artist", and not "so easy to upgrade that it can be done automatically".

See e.g.

- https://jmonkeyengine.github.io/wiki/jme3/advanced/pbr_part1.html about the pros/cons of each model.
- https://instantuv.org/wp-content/uploads/2017/03/pbr2016.pdf mentions both these approaches.
- https://docs.unity3d.com/Manual/StandardShaderMaterialCharts.html shows both workflows in Unity PBR (standard) material.

However, it seems to me that X3D should adopt the "metallic-roughness" model of PBR. Reasons:

- This is what glTF did. That's the most important reason. glTF only uses the metallic-roughness version. So if we want easy and perfect interoperability with glTF 2.0 (and I think we should), then we need to also adopt the metallic-roughness version, or (like e.g. Unity3d) allow to choose between metallic-roughness and specular-glossiness .

- Allowing both PBR models (metallic-roughness and specular-glossiness) means more complication in the spec. If the glTF decided that only metallic-roughness is enough, then it's likely also true for X3D.

- Even though Unity allows to choose between these two approaches, they still do not convert non-PBR materials to PBR with specular-glossiness. This suggests that the automatic conversion is not possible, at least not in a way that would be acceptable to *all* the models in the wild.

- Some more arguments are in https://jmonkeyengine.github.io/wiki/jme3/advanced/pbr_part1.html (see the "pros" / "cons" in "Metalness workflow" / "Specular workflow" there. To me, it seems that the metallic-roughness workflow is a winner: less texture space, easier color concept. The only advantage of specular-glossiness is that it allows easier upgrade for graphic artists, but since this upgrade cannot be automated anyway, this advantage is not big.

    Also note that in X3D standard (if you don't consider `CommonSurfaceShader`, which is not a standard node), there is no way to specify specular maps in X3D. So upgrading from "Phong lighting model -> PBR metallic-roughness" may pose a similar difficulty as upgrading "Phong lighting model -> PBR specular-glossiness" for the artists. TODO: This is something that would be nice to check in practice, of course. I hope to check it once I implement PBR in view3dscene/Castle Game Engine.

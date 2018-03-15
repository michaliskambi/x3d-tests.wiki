# What is a Physically-based Rendering?

It's a different lighting model. Instead of using terms like "diffuse" and "specular" (Phong lighting model), it uses terms like "albedo", "roughness" and "reflectivity". There is no straight 1-1 correspondence or conversion between these two lighting models.

Useful resources:

* https://www.marmoset.co/posts/basic-theory-of-physically-based-rendering/
* https://www.marmoset.co/posts/physically-based-rendering-and-you-can-too/
* glTF 2.0 materials use PBR:
    * https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#materials
    * https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#appendix-b-brdf-implementation
* Mail from Leonard Daly to x3d-public about glTF materials, linking to even more useful resources: http://web3d.org/pipermail/x3d-public_web3d.org/2017-September/007470.html

In the context of X3D, there is a paper _"A unified GLTF/X3D extension to bring physically-based rendering to the web"_ from Web3D '16.

* https://dl.acm.org/citation.cfm?id=2945293
* https://instantuv.org/wp-content/uploads/2017/03/pbr2016.pdf
* Andreas Plesch posted the most relevant excerpt from the above paper: http://web3d.org/pipermail/x3d-public_web3d.org/2017-December/007892.html .

**If you don't have time to read all the above references, then read only this:**
* What is PBR: https://www.marmoset.co/posts/basic-theory-of-physically-based-rendering/
* A concise summary how PBR could look like in X3D: http://web3d.org/pipermail/x3d-public_web3d.org/2017-December/007892.html

# Why do we want it?

* Looks better.
    * Because it is more physically-accurate (although the mere usage of PBR equations doesn't make you physically-accurate, you still have to choose correct parameters for everything).
    * Because "everything is shiny", which means that more things cast realistic reflections. Typically, you need for this environment textures (cubemaps), which in the simplest case could be `ImageCubeMapTexture` (although of course could be also `GeneratedCubeMapTexture`, if you want dynamic environment).

* Is a standard:
    * In glTF >= 2.
    * In Unity3d >= 5. 

# Compatibility

If we don't want to break backward compatibility, then the old `Material` node must still be kept in X3D specification, along with it's lighting equations. Using `PhysicalMaterial` instead of `Material` is just an option.

It's not that weird having PBR and non-PBR.

Unity3d has it too. Unity3d 5.x still offers old (non-PBR) materials from Unity3d <= 4.x. It also does *not* convert non-PBR materials to PBR when importing a project (as there's no perfect conversion).

# Is this critical?

It is standard in some popular technologies (glTF, Unity3d) nowadays.

That said, the old lighting model also still works, and is used in applications (including games):

* For applications that don't strive to have maximum realism, it's not really critical.
* Unity3d 5.x still offers old (non-PBR) materials from Unity3d <= 4.x. It also does *not* convert non-PBR materials to PBR when importing a project (as there's no perfect conversion).

# Personal summary (Michalis)

* The old model (non-PBR) must be kept anyway. It is normal to have both non-PBR and PBR possible.

* The new model (PBR) is well-researched and specified. We have glTF spec, we have spec how to do it in X3D.

My thoughts: The new model (PBR) is the way of the future, but no-one will stop using X3D because it has non-PBR materials as of today. As long as we will make it clear that we plan to incorporate `PhysicalMaterial` in the near future. So I'm fine with saying for X3D 4.0 _"We plan to include `PhysicalMaterial` in X3D 4.1. In the meantime, this is how it will probably look like: " (and point people to the article  _"A unified GLTF/X3D extension to bring physically-based rendering to the web"_ --- links above).
 for now it may be OK to just prominently signal that we consider including 
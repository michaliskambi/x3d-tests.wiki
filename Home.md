This wiki collects some Michalis Kamburelis thoughts about the (X3D standard for 3D models)[https://castle-engine.io/vrml_x3d.php]. I'm the author of [Castle Game Engine](https://castle-engine.io/), a game engine using X3D intensively (both as internal scene graph, and as the primary format to interchange 3D models).

# Important X3D missing features and bugs

This is a wish-list of larger things that I would like to see in the X3D standard. Some of these
wishes have a solution in existing extensions (not just from Castle Game Engine). I emphasize that this is from the point of view of a game engine, biased by my own views.

High priority:

- [[Include CommonSurfaceShader in the official X3D specification]]

- [[Make RGB and grayscale textures treatment consistent]]

Lower priority:

- [[Shadows]]

- [[Binary meshes]]

The "lower priority" doesn't mean that they are less important (both shadows and binary meshes are _incredibly important_ for a modern game engine), but it means that including them in the official X3D standard is not _very_ important. It is also _moderately important_ :) For now, we can live with these features being only extensions (not yet available in the X3D standard).

Lowest priority: Consider also other [extensions from Castle Game Engine that could be generally useful in the X3D standard](http://web3d.org/pipermail/x3d-public_web3d.org/2017-April/006345.html).

# Other X3D specification problems

* [[Clarify the usage of quotes and backslashes for MFString and SFString in XML encoding]]

* [[Incompatibility in how relative URLs are resolved, when used together with EXTERNPROTO]]

* [Multi-texturing problems (description, along with test cases and screenshots)](https://castle-engine.io/x3d_multi_texturing.php)
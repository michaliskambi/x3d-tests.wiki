This GitHub repository contains some X3D tests and comments by Michalis Kamburelis. I'm the author of [Castle Game Engine](https://castle-engine.io/), a game engine using X3D intensively (both as internal scene graph, and as the primary format to interchange 3D models).

# Important X3D missing features and bugs

This is a wish-list of larger features that I would like to see in the X3D standard. Some of these
wishes have a solution in existing extensions (not just from Castle Game Engine). I emphasize that this is from the point of view of a game engine, biased by my own views.

High priority:

- [[Include CommonSurfaceShader in the official X3D specification]]

- [[Make RGB and grayscale textures treatment consistent]]

Lower priority:

- [[Shadows]]

- [[Binary meshes]]

Lowest priority: Consider also other [http://web3d.org/pipermail/x3d-public_web3d.org/2017-April/006345.html](extensions from Castle Game Engine that could be generally useful in the X3D standard)

# Other X3D specification problems

* [[Clarify the usage of quotes and backslashes for MFString and SFString in XML encoding]]

* [[Incompatibility in how relative URLs are resolved, when used together with EXTERNPROTO]]

* [Multi-texturing problems (description, along with test cases and screenshots)](https://castle-engine.io/x3d_multi_texturing.php)
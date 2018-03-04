# Include CommonSurfaceShader in the official X3D specification

This node allows to easily use bump mapping, specular maps and other modern material features.

About CommonSurfaceShader:

* Castle Game Engine documentation: https://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_common_surface_shader , contains also some comments about Instant Reality and X3DOM compatibility.
* Instant Reality documentation: http://doc.instantreality.org/tutorial/commonsurfaceshader/ , http://doc.instantreality.org/documentation/nodetype/CommonSurfaceShader/ 
* X3DOM documentation: https://doc.x3dom.org/author/Shaders/CommonSurfaceShader.html
  
CommonSurfaceShader also "covers" many use-cases where one may wonder about using shaders and multi-texturing. So it also makes explicit shader code less necessary (mitigating the need for _"Programmable Shaders"_ component and my ["Compositing shaders" extensions](https://castle-engine.io/compositing_shaders.php)). They also make X3D multi-texturing nodes less necessary ([mitigating the need to fix existing multi-texturing problems](https://castle-engine.sourceforge.io/x3d_multi_texturing.php)).

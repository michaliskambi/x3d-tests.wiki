The ExternalGeometry and Shape Resource Containers from X3DOM seem like a perfect solution, see https://doc.x3dom.org/author/Geometry3D/ExternalGeometry.html . 

Simply reusing existing glTF standard is the right course of action here, IMHO.

Note that older X3D _binary encoding_ is not a full solution to this:

* The goal is fast delivery to GPU, with interleaved data. We do not (only) desire fast parsing and better compression.
* And X3D _binary encoding_ is unfortunately not popular enough. E.g. Blender exporter cannot generate such models.
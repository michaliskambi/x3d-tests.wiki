## Proposition

We propose adding `Tangent` node to X3D:

```
Tangent : X3DGeometricPropertyNode {
  MFVec4f    [in,out]      vector      []
}
```

Along with a field to specify it:

```
X3DComposedGeometryNode {
  ...
  SFNode     [in,out]      tangent     NULL      
}
```

Note: It is always optional. 

Note 2: No need for `tangentPerVertex`, `tangentIndex` etc. The `Tangent` assignment can follow normal vectors.

## Current State

As of now, both X_ITE and Castle Game Engine have extensions to define Tangent node.

So we have invented the "Tangent" node independently in 2 implementations and, predictably, they are unfortunately similar-but-not-exactly the same. Links where you can notice a difference:

- https://create3000.github.io/x_ite/components/rendering/tangent/ ,
- https://castle-engine.io/x3d_implementation_rendering_extensions.php#section_ext_tangent

Also glTF format has them. See https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#meshes-overview , information about "TANGENT".

Note from Michalis: We will change Castle Game Engine's Tangent node in the future, to match better both X_ITE and glTF, thus we will have matching definitions with X_ITE. X_ITE approach is better, `Tangent.vector` should be 4D, just like glTF.

## Why this is useful

To dispel some incorrect statements:

- The tangent vectors are *not* a replacement for knowing normal vectors (nor is the other way around).

- And just because the model provides normal vectors -- doesn't mean that tangent vectors are already precisely 100% determined. 

    There are multiple similar algorithms to determine tangent vectors. The normal vector alone doesn't yet define the tangent -> because in a 3D space, if you have a normal vector -> you still have infinite possible values for a vector "orthogonal to normal". So tangent vectors are auto-calculated (when not explicitly provided) to match the normal vectors, but *also* to match the texture coordinates used for normal maps. There are edge-cases when it is just not obvious what should be the "perfect tangent" so various implementations (MikkTSpace is just one example) can do different things.

Ultimately, the "perfect tangent value" is the one that was used to bake the normalmaps. If the authoring tool (like Blender) that you used to make normalmaps used a bit different algorithm to calculate tangents than your renderer -> then the rendering of normalmaps will be slightly "off".

There's a nice screenshot in https://gamedev.stackexchange.com/questions/146855/how-do-you-compute-the-tangent-space-vectors-with-normals-given-in-the-mesh , scroll to "There are multiple ways to generate tangent spaces for a mesh, and not all of them agree on the result.". The screenshot there shows subtle problems that result from having authoring tool and renderer calculate a *bit* different tangent vectors.

So the perfect thing to do, from a renderer, is to *not* calculate the tangent vectors, instead take the tangent vectors as provided by the authoring tool. That exactly why glTF has tangents, and why X_ITE and Castle Game Engine support them too -- we don't just discard tangent values from glTF (only to auto-calculate them), we prefer to take tangent values recorded in the 3D model, because this makes really good rendering.

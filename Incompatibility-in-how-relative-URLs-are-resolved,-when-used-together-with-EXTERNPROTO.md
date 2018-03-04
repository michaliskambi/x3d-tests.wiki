We have uncovered a serious incompatibility in handling of relative URLs when combined with EXTERNPROTO. Instant Reality player and view3dscene behave one way, while BS Contact and Cortona behave in another, completely different way. The incompatibility only affects browsers that handle EXTERNPROTO, so testing X3DOM or x-ite is not relevant here.

So we have two very different implementations of this in released browsers.

The issue (and what to do forward) is made even more difficult because, in my mind, both approaches are somewhat wrong, i.e. surprising and undesired in some (but different) scenarios by the user.

Instant Reality player and view3dscene resolve URLs with respect to the *file that contains the node that contains this URL*. Note that this is not *file that contains the URL".

So this is handled as expected:

Post my example

But this is handled in a fashion unexpected for normal user. There's no way to pass reliable relative URL to a prototype on some different server.

Post JA example.

BS Contact and Cortona override the base URLs in expanded prototype (used to resolve relative URLs) to match the URL of the file with EXTERNPROTO declaration. This makes this case behave as expected:

But, on the other hand, this is weird:

The PROTO author cannot reliably use relative URLs to refer to resources relative to the file that defines the prototype. The URLs are resolved with respect to the file that instantiates this prototype, so each instance may refer to different file (texture, inlined 3d model etc.).

We added in view3dscene a special new flag RebaseRelativeUrlsInProtos to make it (partially) compatible with BS Contact in this regard. By default, view3dscene (past and future) is compatible 100% with Instant Player in this regard.

The X3D specification has only this to say: xxxx . Which may hint at Instant Reality / view3dscene being more correct, but it's far from obvious or unambiguous.

The perfect behavior way (but this is something that noone implements, and specification doesn't allow it definitely) is to resolve URLs always with respect to the file in which they are defined. But this requires storing base URL at each field (not at node) to make both cases presented above OK. So it does make implementation more complicated, and possibly more memory-hungry (additional info per *every* field is a significant cost in some scenes). But it would make things always behave correctly.

For a complete testcase, exercising various edge-cases around this, see demo-models xxxx.


As the X3D is an open standard, I propose to maintain and improve it exactly like open-source software:

Publish the specification sources on GitHub, and allow people to submit _pull requests_ versus the specification.

The _"pull request"_ is how you show proposed changes (what to remove, what to add) in the XXI-st century:) We have this cool technology of version control, diffs and pull requests, and code reviews, integrated in GitHub (and other platforms), it would be great to just use it for the development of X3D specification.

Examples where this works:

- glTF specifications from Khronos. 

    Look how cool is this: https://github.com/KhronosGroup/glTF/ 
    
    You can read the specification, see all the changes, and you're only a few clicks away from _forking_ the spec to create a _pull request_ to _propose a change_. Like this: https://github.com/KhronosGroup/glTF/pull/1147 . Everyone sees the proposed changes ( https://github.com/KhronosGroup/glTF/pull/1147/files ), everyone can comment (using the "conversations" or even GitHub "code review" system which allows to easily request changes in the middle of text). When the consensus is reached and the change is accepted -- someone with permission just clicks _"merge"_ and it is committed, a commit looks like this: https://github.com/KhronosGroup/glTF/commit/ac92c9214f27e21cfcd8d18b969c39a80dd6e15d#diff-a787a363bd89618cda440f087cd0e0e1 .

- https://github.com/KhronosGroup/Vulkan-Docs
- https://github.com/KhronosGroup/WebCL
- https://github.com/mozilla/webxr-api

I dream that something like this would be possible with X3D specification. Technically, it should be really easy to set up --- upload the specifications sources (publicly) on GitHub. (Or GitLab or other alternatives.). Of course I'm not aware of any legal hurdles on the way to this, so I realize that internally it may not be so easy... But, since Khronos is doing it for their specs, surely it's possible?
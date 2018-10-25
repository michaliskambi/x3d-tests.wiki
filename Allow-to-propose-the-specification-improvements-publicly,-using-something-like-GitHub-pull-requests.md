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

I believe that GitHub "pull requests" are much better way to collaborate than the current Web3D "spec comment" form (backed by closed Mantis and closed Web3D repo).

I dream that something like this would be possible with X3D specification. Technically, it is trivial to achieve -- just open (for public view) the existing GitHub repository with Web3D specifications.

In the long-run, it will definitely result in a better X3D specification. And this, in turn, will bring more members to Web3D consortium.

I know that there are concerns that _"making the X3D specifications completely open will diminish the membership benefits"_. (Right now, only members have access to the draft spec.) But I believe that:

1. This would be more than "made up", by having better X3D specification, attracting more contributors to X3D, and effectively having more _"potential members"_. Some of those _"potential members"_ will become _members_, even if the benefits of membership will be smaller than they are today.

2. X3D needs to do this at some point anyway, to stay competitive.

# What do I mean by "X3D needs to stay competitive"?

[Khronos glTF 2.0 specification](https://github.com/KhronosGroup/glTF/) is developed today in more open fashion than X3D (everything open on GitHub), and it has various advantages over X3D (PBR, binary encoding that is GPU-friendly), and has better support from tools (e.g. Blender's glTF exporter supports animations, while Blender's X3D exporter doesn't).

X3D, in turn, has a number of advantages over glTF (it defines a scene graph, it supports sensors, interactions, scripts; in general X3D is more focused on describing "3D interactive world", not only "3D asset interchange format"). That is why I'm using X3D, after all.

By glTF has a number of benefits over X3D, and we know it. That is why my [Castle Game Engine](https://castle-engine.io/planned_features.php) will also be integrated with glTF (although by converting it to X3D scene graph). That is why we think about aligning X3D more closely with glTF feature set, and allow to reference glTF scenes from X3D.

For some use-cases, having both X3D and glTF (e.g. glTF models references inside a larger X3D file) makes sense. But for simple use-cases, it doesn't make sense to invest into implementing 2 non-trivial 3D formats. It is better to implement a single 3D format. And people today are often choosing to adopt glTF for this purpose, not X3D. And I believe that the "more open" nature of glTF plays a factor here, as it also boosts the glTF specification quality.
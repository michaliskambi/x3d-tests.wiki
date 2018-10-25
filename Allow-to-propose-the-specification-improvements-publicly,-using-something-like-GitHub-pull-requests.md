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

I dream that something like this would be possible with X3D specification. Technically, it is trivial to achieve -- just open (for public view) the existing GitHub repository with Web3D specifications.

I believe that GitHub "pull requests" (or simpler "issues") are much better way to collaborate than the current Web3D "spec comment" form (backed by closed Mantis and closed Web3D repo). 

- GitHub "issues" are a nice simple bugtracker. 
- GitHub "pull requests" are like an issue, with additional attached "proposed modification" that can be comfortably created, discussed and applied.

In the long-run, it will result in a better X3D specification. And this, in turn, will bring more members to Web3D consortium.

I know that there are concerns that _"making the X3D specifications completely open will diminish the membership benefits"_. (Right now, only members have access to the draft spec.) But I believe that:

1. This would be more than "made up", by having better X3D specification, attracting more contributors to X3D, and effectively having more _"potential members"_. Some of those _"potential members"_ will become _members_, even if the benefits of membership will be smaller than they are today.

2. X3D needs to do this at some point anyway, to stay competitive.

# What do I mean by "X3D needs to stay competitive"?

[Khronos glTF 2.0 specification](https://github.com/KhronosGroup/glTF/) is developed today in more open fashion than X3D (everything open on GitHub), and it has various advantages over X3D (PBR, binary encoding that is GPU-friendly), and has better support from tools (e.g. Blender's glTF exporter supports animations, while Blender's X3D exporter doesn't).

X3D, in turn, has a number of advantages over glTF (it defines a scene graph, it supports sensors, interactions, scripts; in general X3D is more focused on describing "3D interactive world", not only "3D asset interchange format").

What should a potential new developer choose as their "preferred" 3D format? If you look at the landscape of 3D formats _that have an open specification *and* a rich set of features_, you only have:

1. glTF
2. X3D
3. Collada

[Collada didn't get much activity after 2008](https://en.wikipedia.org/wiki/COLLADA). Khronos (who was one part behind Collada, the other part being Sony) is obviously more interested in glTF now. So we can easily cross Collada from that list.

Between X3D and glTF, Michalis short opinion is: *If you only want to "interchange" 3D models, glTF is now better. If you want a "scene graph", X3D is better.*

In [Castle Game Engine](https://castle-engine.io/planned_features.php) I plan to get both benefits, by loading glTF 2.0 into X3D scene graph (augmented with some nodes for PBR and binary meshes). In next X3D specification, we openly consider ways to reference glTF meshes from X3D. But this means that a potential "X3D adopter (on the developer side)" needs to implement two 3D formats to get all the benefits: X3D and glTF.

Most people who wonder "what should be the preferred 3D format in my application" will probably choose to _focus their implementation on a single 3D format_. And most of them will choose glTF 2.0 now, because it already has various features that are only in the "planning stage" for X3D. This trend, tn turn, diminishes the number of potential adopters of X3D, potential people who would improve X3D spec, or who would improve X3D tools (like exporters from 3D modeling software to X3D).

So by "X3D should stay competitive" I mean that X3D has to get more features that "align" it with glTF, like PBR. If not, X3D usage will drop and eventually vanish.

We already plan to add PBR, and everyone agrees we want it. But the question remains: "how to extend X3D specification efficiently (preserving high quality of the specification, but also not spending 10 years on it)". I believe that the answer is:
- opening the specification more to public contributions, 
- and adopting, for the X3D specification development, the same processes that are used for open-source software.
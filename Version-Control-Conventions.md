# Version Control Conventions

## Commit Messages

Every commit needs a message describing what has changed.
<br/>
We use the format `<Type> [Scope]: Description`.

The type describes what the point of the commit is.
|Type|Meaning|
|:---|:------|
|Art|Changes to assets, textures, materials, etc.|
|Feat|Changes to a feature.|
|Fix|Bug fixes and other problem fixing.|
|Project|Changes to the project and project settings/plugins.|
|Refactor|Optimalisation and restructuring.|
|Rendering|Changes that affect rendering, shaders, lighting, etc.|
|Scene|Changes to scenes and levels.|

The scope describes what is being affected by the commit.
<br/>
For example, `<Art> [Player]` means that art on the player has changed.

The description is a short summary of what has been worked on.
<br/>
For example, `<Art> [Player]: Added eyes to character material` makes it clear what the commit did.
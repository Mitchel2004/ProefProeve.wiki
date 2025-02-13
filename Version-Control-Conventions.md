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

## Branches

### Main

The [`main`](https://github.com/Mitchel2004/ProefProeve/tree/main) branch is only used for finished versions. Those versions should also have a build published in [Releases](https://github.com/Mitchel2004/ProefProeve/releases).

### Develop

The [`develop`](https://github.com/Mitchel2004/ProefProeve/tree/develop) branch is where finished features/changes are pushed to. It should not contain any errors and could be a playable demo.

### Art

The [`art`](https://github.com/Mitchel2004/ProefProeve/tree/art) branch is where all finished art is pushed to. This is separate from [develop](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#develop) to prevent problems with art and code.
<br/>
`develop` should first merge into `art` so bugs can be fixed on the `art` branch, afterwhich it can be merged into `develop`.

### Folders

#### Feature

In the feature folder are all branches that are working on a feature.
<br/>
Examples: `feature/PlayerMovement`, `feature/WidgetInteraction`

#### Art

In the art folder are all branches that contain an art component.
<br/>
Examples: `art/BlockoutLevel`, `art/StartUI`
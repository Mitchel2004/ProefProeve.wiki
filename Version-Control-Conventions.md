# Version Control Conventions

## Git with Sourcetree

### Cloning

To start working on a GitHub project, you need to clone it. Go to the project on GitHub, and find the green Code button on the main page. There you can copy the URL of the repository.

![Copy](https://github.com/user-attachments/assets/87428400-5bf1-4267-8252-3d6abc1639fa)

### Fetching
The first thing you should do when you want to do something on Sourcetree, is fetching. Fetching checks for updates in Git, so you don't accidentally pull something that you don't want and didn't know existed.

![Fetching](https://github.com/user-attachments/assets/b94e8dac-9af9-4337-91cc-8b0e5c79dd49)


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

---

## Branches

### Main

The [`main`](https://github.com/Mitchel2004/ProefProeve/tree/main) branch is only used for finished versions. Those versions should also have a build published in [Releases](https://github.com/Mitchel2004/ProefProeve/releases).

### Develop

The [`develop`](https://github.com/Mitchel2004/ProefProeve/tree/develop) branch is where finished features/changes are pushed to. It should not contain any errors and should have the possibility to be a playable demo.

### Folders

#### Feature

In the feature folder are all branches that are working on a feature. After a feature is finished and passed the review, a pull request can be made to merge it with `develop`.
<br/>
Examples: `feature/PlayerMovement`, `feature/WidgetInteraction`

#### Art

In the art folder are all branches that contain an art component. After the art is reviewed and implemented, a pull request can be made to merge it with `develop`.
<br/>
Examples: `art/BlockoutLevel`, `art/StartUI`

---

## Pull Requests

When a branch has been finished, a [pull request](https://github.com/Mitchel2004/ProefProeve/pulls) can be made. This will allow other collaborators to review and test the changes before it is merged with another branch.

The title of the new pull request should be the full name of the branch, for example: `feature/PlayerMovement`.
<br/>
The description of the pull request should explain in more detail what the changes are and how they can possibly be tested.
<br/>
The files that were changed should be clearly listed so other people know where to look for the files.

After any feedback has been processed, the branch may be merged with the target branch.

### Feedback
#### Art
* Models have the correct scale when put in the level.
* Assets have the correct pivot point.
* Assets either have no collision or the collision is non obstructive for the rest of the level.
* Assets follow the [asset naming conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Code-Conventions#file-names).

#### Dev
* Code is non-repetitive and decoupled.
* Blueprints follow the [blueprint conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Code-Conventions#blueprints).
* Code follows the [code naming conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Code-Conventions#variables--function-names).
* Assets follow the [asset naming conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Code-Conventions#file-names).

# Version Control Conventions

## Git with Sourcetree

### Cloning

To start working on a GitHub project, you need to clone it. Go to the project on GitHub, and find the green Code button on the main page. There you can copy the URL of the repository.

![Copy](https://github.com/user-attachments/assets/87428400-5bf1-4267-8252-3d6abc1639fa)

Then you can open Sourcetree and go to the cloning page.

![Clone](https://github.com/user-attachments/assets/62b444e6-eeb9-471a-9396-7aa9835052f4)

There you can paste the URL in the first input (Source Path) and choose a location in the second input (Destination Path). The location should be an empty folder on your device. After that, you can press Clone.

![Paste](https://github.com/user-attachments/assets/38f9b4df-33d5-43a0-98fa-390a7ebac57b)

### Fetching
The first thing you should do when you want to do something on Sourcetree, is fetching. Fetching checks for updates in Git, so you don't accidentally pull something that you don't want and didn't know existed. Do this by pressing Fetch and then OK.

![Fetching](https://github.com/user-attachments/assets/b94e8dac-9af9-4337-91cc-8b0e5c79dd49)

### Branches

On the left side you can view all the branches of the project. Under Branches are all your local branches (the ones on your device). Under Remotes are all the online branches (the ones on GitHub). All remote branches start with `origin/`. To switch to a branch, double click it. Once you switch to a remote branch, it is copied to your local branches.

![Branches](https://github.com/user-attachments/assets/9ce74ce0-9a84-41aa-a470-158a55e49e5f)

**If you switch branches, make sure you fully close Unreal Engine!** And if you still have uncommitted changes, switching will fail. If you then still need to switch without committing, you can [Stash]() your changes.

#### Creating

When working on a new userstory, you should create a new branch. New branches should always start from `develop`. So when you're on the `develop` branch, press Branch in the menu.

![Branch](https://github.com/user-attachments/assets/27f2926f-f331-4f92-995b-f62294cfeb69)

Then you can enter a name for the branch, following the [naming conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#folders).

![Create](https://github.com/user-attachments/assets/85ff27f6-9ce1-46b5-8e90-912463817435)

#### Main

The [`main`](https://github.com/Mitchel2004/ProefProeve/tree/main) branch is only used for finished versions. Those versions should also have a build published in [Releases](https://github.com/Mitchel2004/ProefProeve/releases).

#### Develop

The [`develop`](https://github.com/Mitchel2004/ProefProeve/tree/develop) branch is where finished features/changes are pushed to. It should not contain any errors and should have the possibility to be a playable demo.

#### Folders

##### Feature

In the feature folder are all branches that are working on a feature. After a feature is finished and passed the review, a [pull request](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#pull-requests) can be made to merge it with `develop`.
<br/>
Examples: `feature/PlayerMovement`, `feature/WidgetInteraction`

##### Art

In the art folder are all branches that contain an art component. After the art is reviewed and implemented, a [pull request](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#pull-requests) can be made to merge it with `develop`.
<br/>
Examples: `art/BlockoutLevel`, `art/StartUI`

##### Demo

In the demo folder are all branches of which a demo build has been made. No work should be done on these branches. They should only have a demo build that is published on the Releases page.

### Pulling

If a 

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

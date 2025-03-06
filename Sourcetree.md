# Sourcetree

## Cloning

To start working on a GitHub project, you need to clone it. Go to the project on GitHub, and find the green Code button on the main page. There you can copy the URL of the repository.

![Copy](https://github.com/user-attachments/assets/87428400-5bf1-4267-8252-3d6abc1639fa)

Then you can open Sourcetree and go to the cloning page.

![Clone](https://github.com/user-attachments/assets/62b444e6-eeb9-471a-9396-7aa9835052f4)

There you can paste the URL in the first input (Source Path) and choose a location in the second input (Destination Path). The location should be an empty folder on your device. After that, you can press Clone.

![Paste](https://github.com/user-attachments/assets/38f9b4df-33d5-43a0-98fa-390a7ebac57b)

## Fetching
The first thing you should do when you want to do something on Sourcetree, is fetching. Fetching checks for updates in Git, so you don't accidentally pull something that you don't want and didn't know existed. Do this by pressing Fetch and then OK.

![Fetching](https://github.com/user-attachments/assets/b94e8dac-9af9-4337-91cc-8b0e5c79dd49)

## Branches

On the left side you can view all the branches of the project. Under Branches are all your local branches (the ones on your device). Under Remotes are all the online branches (the ones on GitHub). All remote branches start with `origin/`. To switch to a branch, double click it. Once you switch to a remote branch, it is copied to your local branches.

![Branches](https://github.com/user-attachments/assets/9ce74ce0-9a84-41aa-a470-158a55e49e5f)

**If you switch branches, make sure you fully close Unreal Engine!** And if you still have uncommitted changes, switching will fail. If you then still need to switch without committing, you can [Stash]() your changes.

### Creating

When working on a new userstory, you should create a new branch. New branches should always start from `develop`. So when you're on the `develop` branch, press Branch in the menu.

![Branch](https://github.com/user-attachments/assets/27f2926f-f331-4f92-995b-f62294cfeb69)

Then you can enter a name for the branch, following the [naming conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#folders).

![Create](https://github.com/user-attachments/assets/85ff27f6-9ce1-46b5-8e90-912463817435)
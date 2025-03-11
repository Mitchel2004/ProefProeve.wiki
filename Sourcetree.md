# Sourcetree

### Notice: **Always make sure Unreal Engine is fully closed before doing anything on Sourcetree/Git**

## Cloning

To start working on a GitHub project, you need to clone it. Go to the project on GitHub, and find the green "Code" button on the main page. There you can copy the URL of the repository.

![Copy](https://github.com/user-attachments/assets/87428400-5bf1-4267-8252-3d6abc1639fa)

Then you can open Sourcetree and go to the cloning page.

![Clone](https://github.com/user-attachments/assets/62b444e6-eeb9-471a-9396-7aa9835052f4)

There you can paste the URL in the first input (Source Path) and choose a location in the second input (Destination Path). The location should be an empty folder on your device. After that, you can press Clone.

![Paste](https://github.com/user-attachments/assets/38f9b4df-33d5-43a0-98fa-390a7ebac57b)

## Fetching
The first thing you should do when you want to do something on Sourcetree, is fetching. Fetching checks for updates in Git, so you don't accidentally pull something that you don't want and didn't know existed. Do this by pressing "Fetch" and then "OK".

![Fetching](https://github.com/user-attachments/assets/b94e8dac-9af9-4337-91cc-8b0e5c79dd49)

## Branches

On the left side you can view all the branches of the project. Under "Branches" are all your local branches (the ones on your device). Under "Remotes" are all the online branches (the ones on GitHub). All remote branches start with `origin/`.

To switch to a branch, double click it. Once you switch to a remote branch, it is copied to your local branches.

![Branches](https://github.com/user-attachments/assets/9ce74ce0-9a84-41aa-a470-158a55e49e5f)

**If you switch branches, make sure you fully close Unreal Engine!** And if you still have uncommitted changes, switching will fail. If you then still need to switch without committing, you can [Stash](https://github.com/Mitchel2004/ProefProeve/wiki/Sourcetree#stashing) your changes.

### Creating

When working on a new userstory, you should create a new branch. New branches should always start from `develop`. So when you're on the `develop` branch, press "Branch" in the menu.

![Branch](https://github.com/user-attachments/assets/27f2926f-f331-4f92-995b-f62294cfeb69)

Then you can enter a name for the branch, following the [naming conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#folders).

![Create](https://github.com/user-attachments/assets/85ff27f6-9ce1-46b5-8e90-912463817435)

## Pulling

If a new version of a branch is available, which means there are updated files on the remote branch, you can pull those changes to your local branch. After you fetched changes, you can see if there is anything to pull by looking if there is a number on the "Pull" button. Press "Pull" while you're on the branch you want to pull the changes of to update your local branch, then press "OK". **Make sure you fully close Unreal Engine before doing this!**

![Pull](https://github.com/user-attachments/assets/7b2ed3df-a6c0-4cf5-9acd-8254558d1e18)

## Stashing

Stashing is not recommended, but can be useful when absolutely needed. Stashing is when you move your working files and save them for later, instead of committing them. An example for this use is when you need to check the remote branch without your changes.

When you press "Stash" you can type a name for the stash save. This can be a short name of what you were working on.

![Stash](https://github.com/user-attachments/assets/ef99bac2-9d56-4c68-afa5-52a6a905cf99)

![Stash Name](https://github.com/user-attachments/assets/53e8c71f-557b-402b-b705-5b75fc94cb8c)

Stashed saves will be shown on the left side under "Stashes". Right-click them to choose to apply the save into the current branch, or delete the stash and all changes in that stash.

![Stash Example](https://github.com/user-attachments/assets/467c2e1e-8e77-412c-9df9-483c85fda2d6)

![Apply Stash](https://github.com/user-attachments/assets/bc356831-aa88-4f25-8bf6-6e251222d0c5)

## Committing

After you finish working on something or want to save your changes on the remote branch, you have to commit your changes. On the left side under "Workspace" you can go to "File Status". Here you can see your changed files and stage/commit them.

![Workspace](https://github.com/user-attachments/assets/2c136662-a325-4b46-b6ce-8d2cc9a42731)

Staging files means selecting what files you want to commit and push. Usually that's all of them, but not always. You can select files in the bottom window and then press "Stage Selected", or you can simply press "Stage All" to stage all files. The stages files (the ones you will commit) will show in the top window.

![Stage](https://github.com/user-attachments/assets/ae5897a3-32ed-4cf5-a480-a2b9d764d951)

After that, you can write a commit message in the input at the bottom, following the [commit message conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#commit-messages). You can also check the checkbox below to automatically push as well.

![Commit Message](https://github.com/user-attachments/assets/a8c578b2-fc15-47c4-874e-b0db994add01)

## Pushing

After you have committed changes, you can push those commits to the remote branch. This will change the files online to the ones you updated.

![Push](https://github.com/user-attachments/assets/2955b612-e752-4055-a24d-e0121d5e7320)

## Merging

When you need files from another branch or you need to pull the latest `develop` branch into your current branch, you can merge branches. To merge a branch into your current branch, press "Merge" in the menu.

![Merge](https://github.com/user-attachments/assets/43dbd73a-974e-48e4-81f6-744a46d3e8f5)

Then you get a window where you can select the branch/commit that you want to have merged into your current branch. Just click on the commit you need, and press "OK". **Make sure you fully close Unreal Engine before doing this!**

![Merge Branch](https://github.com/user-attachments/assets/f75839ea-6075-4b34-9bd5-829020f8d06d)

### Merge Conflicts


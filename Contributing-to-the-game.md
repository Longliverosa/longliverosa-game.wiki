# Contributing to the game

## Getting the project locally
Before you start, make sure you have a Github account 
And either download a custom git tool or use git using the command line interface (CLI)
All steps shown below use the CLI, if you use a custom git tool, their will usually be buttons which will do the same thing as what is shown below.

### 1. Fork the Repository

1. Go to: `https://github.com/Longliverosa/longliverosa-game`
2. Click the **“Fork”** button in the top-right corner.
3. Select your personal GitHub account.
4. Your fork will be created at:  
   `https://github.com/YourUsername/YourRepo`

---

### 2. Clone Your Fork Locally

Using HTTPS:

```bash
git clone https://github.com/YourUsername/YourRepo.git
cd YourRepo
```

Using SSH:

```bash
git clone git@github.com:YourUsername/YourRepo.git
cd YourRepo
```

---

### 3. Add the Original Repository as a Remote

To keep your fork in sync with the original repository:

```bash
git remote add upstream https://github.com/Longliverosa/longliverosa-game
```

Verify the remotes:

```bash
git remote -v
```

Expected output:
```bash
origin    https://github.com/YourUsername/YourRepo.git (fetch)
upstream  https://github.com/Longliverosa/longliverosa-game (fetch)
```

You should now have the project folder with the project.godot file you can open in the godot editor.

## As a programmer
In order to contribute as a programmer, after getting the project locally, you can edit any of the .tscn or .gd files. In Godot tscn are the 'scenes' which hold the assets and scripts of that specific object, a bit like gameobjects in Unity.
.gd files are the scripts with the custom logic.

## As a level designer
After getting the project locally, start the game using the play button in the Godot editor and click on Level Editor. 
Here you can edit and add new levels.

For more information see the [Level Editor](https://github.com/Longliverosa/longliverosa-game/wiki/Level-editor)

## As an artist
After getting the project locally, add the assets and optionally add them to existing scenes or create new scenes with them.

## Merging your changes
### 1. New branch
To merge your changes, first make sure you are on a new branch:
   - Branches should always start with 'feature/' to indicate you are contributing to a feature
```bash
git checkout -b feature/branch-name-without-spaces
```
### 2. Committing your changes
After you are on a new branch, commit you changes to this branch by first running
```bash
git add .
```
To indicate you want to include all changed files.
And then running
```bash
git commit -m "Commit message clearly describing your changes"
```

### 3. Pushing your changes
To push your changes to the cloud use:
```bash
git push origin feature/branch-name-without-spaces
```

You can then create a pull request using the github website. 

### IMPORTANT NOTE
When creating a pull request, our system automatically does a few checks in order to make sure your changes adhere to the guidelines set.
- First it checks if your branch starts with feature/ in order to ensure that branchnames stay clear.
- It checks if you have agreed to the Contributer License Agreement using your github account, if not, it will provide you with an option to do so.
- Lastly it will check all filenames, variable and function names in the script files on the correct naming scheme. [The script](https://github.com/Longliverosa/longliverosa-game/blob/main/.github/scripts/check_gd_vars.py)




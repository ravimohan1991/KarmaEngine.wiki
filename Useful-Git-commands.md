## Updating submodules

Since this repository has submodules, which are expected to update, I am writing a way to update the repository to latest commit of the submodule. I will take the KarmaEngine example with submodule GLFW.

```
cd KarmaEngine
cd Karma/vendor/GLFW/
git checkout master
git pull origin master
cd ../../../ (to the root directory)
git add .
git commit -m "Updated GLFW submodule"
```
---------------------------------------------------------------

## Cleaning local Git repository with submodules
```
git clean -xfd
git submodule foreach --recursive git clean -xfd
git reset --hard
git submodule foreach --recursive git reset --hard
git submodule update --init --recursive  
```

---------------------------------------------------------------

## Reset Git submodules to a particular commit
```
git reset --recurse-submodules --hard 9e3046842db787eb847e636baf5058f5a6068fe9
```

-----------------------------------------------------------------

## Creating new branch locally and pushing to the remote
```
git checkout -b <branchname>
git push origin <branchname>
```

------------------------------------------------------------------

## Deleting local branch
```
git checkout main
git branch -d(D) <branchname>
```
------------------------------------------------------------------

## Cloning a branch with submodules
```
git clone -b vulkan-obj-loading --recurse-submodules git@github.com:ravimohan1991/KarmaEngine.git
```
-------------------------------------------------------------------

## Re-setting the local repository's remote to new url
```
git remote set-url origin https://git-repo/new-repository.git
```
then test the remote
```
git remote -v
```
---------------------------------------------------------------------
## Adding submodule
```
git submodule add <remote_url> <destination_folder>
```

---------------------------------------------------------------------
## Removing a file
```
git rm <filename>
```
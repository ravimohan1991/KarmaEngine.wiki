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
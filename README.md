# Niyyah Farm

This repository brings together Niyyah Farm projects. The interactive 3D farm design lives in its own repository and is linked here as a Git submodule. [Interactive 3D model repository](https://github.com/builtbyjasim/interactive-3d-model)

## Get started

```sh
git clone --recurse-submodules https://github.com/builtbyjasim/Niyyah_Farm.git
cd Niyyah_Farm/interactive-3d-model
npm ci
npm run dev
```

See the [app README](https://github.com/builtbyjasim/interactive-3d-model#readme) for setup, controls, and tests.

## Update the model in this repository

Commit and push your changes in the app repository first. Then run these Git commands from the Niyyah_Farm root to record the app commit used by this repository.

```sh
git add interactive-3d-model
git commit -m "Update interactive 3D model"
git push --recurse-submodules=check
```

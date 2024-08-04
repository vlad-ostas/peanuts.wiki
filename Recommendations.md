# For contributors

This page has a set of recomendations for contributors. If you are considering being a contributor, please check this page

## Repository structure

This repository has modular structure. Every module is either a github submodule or a folder consisting module's source files.
This is because every module will be built into a library which has its own build settings, tests etc.

Every module that is not 3rdparty consist of at least three folders - "include", "source" and "tests" - and CMakeLists file

Structure example below

``` null
peanuts/
|-- module1/
|   |-- include/
|   |-- source/
|   |-- tests/
|   |  ...
|   |-- CMakeLists.txt
|
|-- module2/
|   |--   ... (similar to module1 structure)
| 
...
|-- CMakeLists.txt
|-- README.md
```

## Codestyle

### Clang

Automated codestyle corrections are set into the
`.clang-tidy` and `.clang-format` files.

### Documentation

We use [Doxygen-style](https://www.doxygen.nl/manual/docblocks.html#docstructure) documentation syntax. In particular, `///`-like documentations are preferred.

### Custom commented tags

While editing the code you may need to add a comment to some place in the code with specific tags (like `todo` or `fixme`)

Tagged comments are recommended to be as in format below:

` some code // tag(author): message `

Here's a list of suggested tags:

- `todo`
- `fixme`
- `note`
- can be added

## Git

### Branching

Our repo has following branches: `main`, `develop` and feature branches.

The `main` branch is for releases only. The `develop` branch is updated more often but can be unstable. It's also the only branch where feature branches are merged into.

Feature branches are the only way to add a feature to the `develop` branch. Feature branches have this name template:

 `feature/*brief feature description*`

 A feature branch is supposed to be associated with related issue.

### Commit messages

To make navigation between commits easier, commits are recommended to have a related module's name in commit message. Example below:

` [module1] [module2] (optional: issue number) commit message `

To know about modules check [Repository structure](#repository-structure).

### Pull requests

To merge a feature to `develop` branch, a pull request should be created.

After review, pull request can be approved or some corrections can be suggested.

> WARNING! before merging your feature, add no-fast-forward to merge policy: 
>
> `git config merge.ff no`
>
> This is required to keep develop brach clean from feature's commits after merging.

After pull request is approved, feature branch can be merged.

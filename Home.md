# Edax wiki

**Edax** is a systems language that looks like C++ but is simpler, safer and more consistent:
immutable by default, checked arithmetic, ownership and borrow checks, data races as compile
errors, errors as values, and compile-time code instead of macros. `edaxc` compiles it to native
code through LLVM.

This wiki is the practical side: how to install it, use the tools, set up projects, solve common
tasks and get past common errors. **The language itself is specified in the repository**, in
[`docs/design/`](https://github.com/Mich-Dich/edax/blob/main/docs/design/README.md), one page per topic
with rules, examples and rationale. The wiki links there instead of copying it, so there is one
place to keep correct.

## Start here

| | |
|---|---|
| [Getting Started](Getting-Started) | Build and install `edaxc`, write a first program and a first `build.ed` project |
| [Learning Edax](Learning-Edax) | Which path to take: the course, the design pages, the examples; a C++ → Edax cheat sheet |
| [Reference](Reference) | Every design page of the language, the standard library and the build system, by topic |

## Using Edax

| | |
|---|---|
| [Tooling](Tooling) | `edaxc` commands, VS Code, debugging, insights, diagnostics |
| [Projects and Builds](Projects-and-Builds) | `build.ed` recipes: layouts, module roots, engines with plugins, C libraries, packages, modes |
| [Cookbook](Cookbook) | Small, tested programs for everyday tasks, and where to find bigger ones |
| [Graphics and Engines](Graphics-and-Engines) | Windows, OpenGL/Vulkan, the Vulkan helpers, the render graph, ECS, UI: how the pieces fit |
| [Troubleshooting](Troubleshooting) | Common compile errors and environment problems, with fixes |
| [FAQ](FAQ) | Why Edax works the way it does |

## The project

| | |
|---|---|
| [Status and Roadmap](Status-and-Roadmap) | What works today, what's planned, what's open |
| [Contributing](Contributing) | Repository layout, tests, adding to the standard library, keeping docs and wiki in sync |

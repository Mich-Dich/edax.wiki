# Projects and Builds

A project is a folder with a `build.ed`: a build script in Edax, run by `edaxc` at compile time. The
rules are in [Build system](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-system.md);
this page is recipes. [Getting Started](Getting-Started#4-a-first-project) has a complete small project.

The skeleton is always the same:

```edax
import std;

namespace build {
    compile_time void build(mut std::build::graph& g) {
        // targets, links, settings ...
    }
}
```

Everything in `build.ed` lives in `namespace build`, and every target imports it, so code reads
build settings as `build::<name>.value()`.

## Recipes

| I want to | How | Details |
|---|---|---|
| Build a program | `g.add_executable(std::build::edax_target{ .name = "app", .root = "src/main.ed" })` | [Targets](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-system.md) |
| Add tests | `g.add_test(...)`, then `edaxc test`; a test passes when `main` returns 0 | same |
| Import `util::log` instead of `src::util::log` | `.modules = "src"` on the target | [Module roots](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-system.md#module-roots) |
| Share code between an engine, its launcher and plugins | `g.export_modules` + `g.import_modules` (below) | same |
| Use a folder of shared or generated code | `g.mount(t, "shaders", "../shared/shader_types")` → `import shaders::material;` | same |
| Link a C library I build | `g.add_c_library`, `g.add_sources`, `g.link` (below) | [Build system](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-system.md) |
| Link a system library | `g.add_system_library(std::build::system_library{ .name = "m" })` | same |
| Use C headers | `g.import_c_headers` | [C and C++ interop](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/interop/c-interop.md) |
| Use a C++ class | `g.wrap_cpp` | same |
| Pull in outside code (git, archive, CMake project) | `g.package(...)`, locked in `build.lock`; `edaxc package ...` | [Packages](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/packages.md) |
| A setting the code reads | `compile_time std::build::setting<T> name = default;`, `g.set(t, name, value)` | [Build system](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-system.md) |
| A command-line option | `g.option(setting, default, "help")` → `-Dname=value` | same |
| My own build mode | a class deriving from `std::build::mode::release` (below) | [Build modes](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-modes.md) |
| Compile shaders or generate files | `g.add_step` with declared inputs and outputs (verified after they run) | [Custom steps](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-system.md#custom-steps-tools-and-generated-files) |
| A plugin with hot reload | `g.add_plugin`, `std::plugin<I>` | [Dynamic libraries and plugins](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/system/dynamic-libraries.md) |
| A shared library | `g.add_shared_library` | same |
| Pack assets into one file | `g.add_archive`, or `edaxc pack` | [Filesystem](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/io/filesystem.md) |
| Replace the global allocator | `g.set_global_allocator` | [Allocators](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/memory/allocators.md) |
| `compile_commands.json` for C/C++ targets | `edaxc build --compile-commands` | [Tooling](Tooling) |

### A C library and libm

From [`example/build.ed`](https://github.com/Mich-Dich/edax/blob/main/example/build.ed):

```edax
std::build::target stats = g.add_c_library(std::build::c_target{ .name = "stats" });
g.add_sources(stats, g.glob("native/*.c"));
std::build::target libm = g.add_system_library(std::build::system_library{ .name = "m" });
std::build::target ffi = g.add_executable(std::build::edax_target{ .name = "ffi", .root = "ffi.ed" });
g.link(ffi, stats);
g.link(ffi, libm);
```

### A build mode of your own

Release without overflow checks (still no undefined behaviour), used as `--mode=fast`:

```edax
namespace build {
    class fast : std::build::mode::release {
    public:
        compile_time std::build::overflow overflow() override { return std::build::overflow::wrap; }
    }

    compile_time void build(mut std::build::graph& g) {
        g.add_mode(fast);
        // ...
    }
}
```

## Layout: an engine with a launcher and plugins

Several projects that import each other's modules, each with its own `build.ed`:

```
workspace/
├── core/                       the engine
│   ├── build.ed                .modules = "src"; g.export_modules(engine, "engine", "src")
│   └── src/
│       ├── entry_point.ed
│       ├── util/log.edh        the engine imports it as util::log
│       └── plugin_system/i_plugin.edh
├── launcher/
│   ├── build.ed                g.dependency(../core); g.import_modules(launcher, core, "engine")
│   └── src/...                 import engine::util::log;
├── plugin/renderer/
│   ├── build.ed                g.add_plugin(...); g.import_modules(renderer, core, "engine")
│   └── src/util/...            its own util::..., separate from the engine's
└── shared/shader_types/        g.mount(renderer, "shaders", "../../shared/shader_types")
```

How it behaves:

- **The first word of an import picks the folder.** `engine::...` reads from the engine's exported
  folder, `shaders::...` from the mount, anything else from the target's own `.modules`. There is no
  search path, so adding a mount never changes what an existing import finds.
- **A file is one module, whatever it's called:** `plugin_system::i_plugin` in the engine and
  `engine::plugin_system::i_plugin` in a plugin are the same module with the same types, which is
  what a plugin API needs.
- **Export only what others may use:** `g.export_modules(engine, "engine", "src/api")` keeps the rest
  of `src` out of other projects' imports.
- **Imported modules are compiled into each importer.** Put state shared at run time in a shared
  library that both link; use imports for interfaces, structs and templates.
- The editor's completion and go to definition use the same roots (nearest `build.ed`); for a file
  outside any project, pass `--modules=DIR` and `--mount=NAME=DIR`.

The exact rules: [Module roots](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-system.md#module-roots).
A runnable version: [`tests/action/build/module_roots_project/`](https://github.com/Mich-Dich/edax/tree/main/tests/action/build/module_roots_project).

## Where builds go

| | Default | Change with |
|---|---|---|
| Build directory | `<root>/build` | `--out-dir=DIR` |
| Programs | `build/<mode>/` | `--bin-dir=DIR` |
| Log of the last build | `build/<mode>/.edax/logs/build.log` | `--no-log-file` |
| Locked package versions | `build.lock` (commit it) | `edaxc package update` |

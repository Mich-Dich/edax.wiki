# Status and Roadmap

**Current version: 0.8.0.** The exact, maintained list of what's not implemented yet is
[`docs/compiler/spec-34-status.md`](https://github.com/Mich-Dich/edax/blob/main/docs/compiler/spec-34-status.md);
this page is the overview (as of December 2026).

## The rule for reading the docs

Everything in [`docs/design/`](https://github.com/Mich-Dich/edax/blob/main/docs/design/README.md)
describes what `edaxc` does **today**, unless it is marked:

- a paragraph `> **Planned:** ...`,
- an item **planned** in a list or table,
- a section **Planned (not implemented yet)** at the end of a page.

[Open questions](https://github.com/Mich-Dich/edax/blob/main/docs/design/OPEN_QUESTIONS.md) are
undecided; [drafts](https://github.com/Mich-Dich/edax/tree/main/docs/design/drafts) are proposals.

## Works today

| Area | |
|---|---|
| Platforms | Linux on x86-64, AArch64, RISC-V 64 (cross-compiling with `--target`); X11 windowing |
| Compiler | LLVM 18–21 backend, debug info (DWARF 5), incremental builds with an object cache, ThinLTO in release, profile-guided builds, SIMD multiversioning |
| Language | everything in the [Reference](Reference) without a Planned mark: ownership and borrow checks, data-race freedom, templates, compile-time code, reflection, annotations, checks, singletons, SIMD, C/C++ interop |
| Library | containers, text, memory, concurrency, files and VFS, args, time, logging, crash handling, plugins with hot reload, ECS, events, math, images, fonts, windowing, OpenGL/Vulkan, Vulkan helpers, render graph, UI |
| Tools | `build.ed` projects with module roots and packages, VS Code (completion, go to definition, insights, debugging), the course and its checker, benchmarks, CI on GCC 14 and Clang |

## Next, in order

1. **A mid-level IR (EIR)**, then check removal beyond what LLVM does (range analysis, hoisting),
   and guaranteed byte-copy moves and in-place construction.
2. **Run-time type info** (`@std::reflect`), compile-time values as static data, more for
   field-generating templates.
3. **Generators and resumable functions**, then fibers.
4. **Template and lambda features** for large libraries (`std::any_of`, `std::function` with an allocator),
   a faster compile-time evaluator and compiled module interfaces on disk.
5. **Windows** (COFF/PDB, the MSVC ABI, a Windows layer under std, Win32 windowing),
   C++ interop extensions, and a language server (`edaxc lsp`).

Smaller planned items live in each page's Planned section, for example: the render graph's async
queues, split barriers and an OpenGL backend; ECS run conditions and relationships; UI clipboard/IME
and menus; filesystem compression and io_uring; font shaping.

macOS is not planned.

# Reference

The reference is the design in the repository, [`docs/design/`](https://github.com/Mich-Dich/edax/blob/main/docs/design/README.md).
Every page there describes what `edaxc` does today; anything not implemented yet is marked **Planned**
where it is described. This page is only an index, so the wiki never disagrees with the design.

Each page has **Rules**, **Examples** and **Rationale**: read the Rationale when you want to know *why*.

## Language

| Topic | Pages |
|---|---|
| Basics | [Lexical structure](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/lexical.md) · [Built-in types](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/types.md) · [Tuples and list literals](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/tuples-and-lists.md) · [Variables](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/variables.md) · [Operators](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/operators.md) · [Casts](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/casts.md) · [Control flow](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/control-flow.md) |
| Functions | [Functions](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/functions/functions.md) · [Lambdas](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/functions/lambdas.md) · [Generators](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/functions/generators.md) |
| Your own types | [Structs](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/user-types/structs.md) · [Classes](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/user-types/classes.md) · [Inheritance and interfaces](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/user-types/inheritance-and-interfaces.md) · [Enums](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/user-types/enums.md) · [Memory layout](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/user-types/layout.md) |
| Errors | [Error handling](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/errors/error-handling.md) · [Checks](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/errors/checks.md) |
| Memory | [Ownership and references](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/memory/ownership-and-references.md) · [Raw pointers and `unsafe`](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/memory/raw-pointers-and-unsafe.md) · [Singletons](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/memory/singletons.md) |
| Organizing code | [Namespaces](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/organization/namespaces.md) · [Headers, sources and modules](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/organization/modules.md) |
| Compile-time code | [Templates](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/compile-time/templates.md) · [Compile-time evaluation](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/compile-time/compile-time.md) · [Metaprogramming](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/compile-time/metaprogramming.md) · [Annotations](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/compile-time/annotations.md) |
| Performance | [Performance](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/performance/performance.md) · [SIMD](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/simd/simd.md) |
| Interop | [C and C++ interop](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/interop/c-interop.md) |

## Standard library

Start at the [overview and map](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/README.md).

| Area | Pages |
|---|---|
| Core | [Utilities](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/core/utilities.md) (ownership helpers, checked arithmetic, bits, hashing, versions) |
| Text | [Strings](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/text/strings.md) · [Formatting and printing](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/text/formatting.md) · [Fonts](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/text/fonts.md) |
| Containers | [Sequences](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/containers/sequences.md) · [Maps](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/containers/maps.md) |
| Memory | [Smart pointers](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/memory/smart-pointers.md) · [Allocators](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/memory/allocators.md) · [Raw memory](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/memory/raw-memory.md) |
| Concurrency | [Threads](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/concurrency/threads.md) · [Synchronization](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/concurrency/synchronization.md) · [Channels](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/concurrency/channels.md) · [Thread pool](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/concurrency/thread-pool.md) |
| Files and system | [Files and environment](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/io/io.md) · [Filesystem](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/io/filesystem.md) · [Command-line arguments](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/io/args.md) · [Dynamic libraries and plugins](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/system/dynamic-libraries.md) · [Processes](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/system/processes.md) |
| Time and logging | [Time](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/time/time.md) · [Logging](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/logging/logging.md) · [Logging output](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/logging/output.md) |
| Engine building blocks | [Events](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/events/events.md) · [ECS](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ecs/ecs.md) · [Math](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/math/math.md) · [Images](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/image/image.md) |
| Windowing and graphics | [Windowing](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/windowing/windowing.md) · [Graphics APIs](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/graphics/graphics.md) · [Vulkan helpers](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/graphics/vulkan.md) · [Render graph](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/graphics/render-graph.md) · [Ready-made renderers](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/graphics/renderers.md) |
| UI | [Core](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ui/core.md) · [Immediate-mode widgets](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ui/immediate.md) · [UIs from types](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ui/forms.md) · [Plots and debug tools](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ui/plots.md) · [Docking](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ui/docking.md) · [Tools and editors](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ui/studio.md) · [Node editor](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ui/nodes.md) · [Styled look](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ui/styled.md) |

## Building

[Build system](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-system.md) ·
[Packages](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/packages.md) ·
[Build modes](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-modes.md) ·
[Build output and diagnostics](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-output.md)

## Not part of the design

- [Open questions](https://github.com/Mich-Dich/edax/blob/main/docs/design/OPEN_QUESTIONS.md): what isn't decided yet.
- [Implementation status](https://github.com/Mich-Dich/edax/blob/main/docs/compiler/spec-34-status.md): every **Planned** item.
- [Drafts](https://github.com/Mich-Dich/edax/tree/main/docs/design/drafts): proposals under review.
- Diagnostic codes: `edaxc explain` lists them; `edaxc explain E4020` explains one.

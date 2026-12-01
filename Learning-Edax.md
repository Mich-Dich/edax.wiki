# Learning Edax

There are three ways in, for three needs. All of them live in the repository; this page helps you pick.

| You want to | Use | Where |
|---|---|---|
| Learn by doing, coming from C++ | **The course**: lessons that explain each feature by how it differs from C++, with an exercise, an exact expected output and a checker | [`course/`](https://github.com/Mich-Dich/edax/blob/main/course/README.md) |
| Understand a rule exactly, and why it is that way | **The design pages**: one topic per page, with Rules, Examples and Rationale | [`docs/design/`](https://github.com/Mich-Dich/edax/blob/main/docs/design/README.md), indexed on [Reference](Reference) |
| See a complete program | **The examples** | [`example/`](https://github.com/Mich-Dich/edax/blob/main/example/README.md) |

## The course

Two tracks, same format. Each lesson has a README, runnable `examples/`, an exercise, hints that open
one at a time, and "Try this afterwards" experiments.

```bash
python3 course/check.py 1           # check language lesson 1
python3 course/check.py s1          # check std lesson 1
python3 course/check.py --status    # one line per lesson
```

- **Language track** (12 lessons): the C++ habits that don't compile, ownership, structs/classes/modules,
  enums and errors, interfaces, templates, lambdas, compile-time code, containers and text, threads,
  `build.ed`, performance and plugins. Lessons 1–4 are the core.
  → [course/README.md](https://github.com/Mich-Dich/edax/blob/main/course/README.md)
- **Standard-library track** (13 lessons): core utilities, sequences, maps, text, memory, math, time,
  files, logging, crash handling, reflection, synchronization, channels and pools. Assumes language lessons 1–10.
  → [course/std/README.md](https://github.com/Mich-Dich/edax/blob/main/course/std/README.md)

When an exercise doesn't build, the checker points at
[`course/ERRORS.md`](https://github.com/Mich-Dich/edax/blob/main/course/ERRORS.md): each error code,
the C++ habit behind it, and the fix.

## Reading the design in order

The design index has a **learning path** (basics → functions → your own types → errors → memory →
organizing code → compile-time code → performance → standard library → building):
[docs/design/README.md#learning-path](https://github.com/Mich-Dich/edax/blob/main/docs/design/README.md#learning-path).

## C++ → Edax cheat sheet

A map for the first days, each line linking to the page with the full rule.

| C++ | Edax | Rule |
|---|---|---|
| `int x = 1; x = 2;` | `mut i32 x = 1; x = 2;` (variables are immutable unless `mut`) | [Variables](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/variables.md) |
| `auto n = 5;` | `u32 n = 5;` or `auto n = 5u32;` (a literal takes the type its context gives it) | [Built-in types](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/types.md) |
| `static_cast<int>(x)` | `cast<i32>(x)` when nothing is lost, else `cast::truncate`, `cast::saturate`, `cast::round`, `cast::checked` | [Casts](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/casts.md) |
| `void f(const T& x)` | `void f(T& x)` | [Ownership and references](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/memory/ownership-and-references.md) |
| `void f(T& x); f(x);` | `void f(mut T& x); f(mut x);` (the caller says `mut` too) | same |
| `std::move(x)` | `move x`; `std::take(mut x)` leaves a default behind | same |
| `Point{1, 2}` | `point{ .x = 1, .y = 2 }` (always designated) | [Structs](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/user-types/structs.md) |
| `class D : public B` with `virtual` | `open class B`, `class D : B`, `virtual` / `override` | [Inheritance and interfaces](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/user-types/inheritance-and-interfaces.md) |
| `switch`, `std::variant` + `std::visit` | `enum` with payloads, `match`, `is` | [Enums](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/user-types/enums.md), [Control flow](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/control-flow.md) |
| exceptions, `std::expected` | `std::result<T, E>`, `?`, panics for bugs | [Error handling](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/errors/error-handling.md) |
| `template<typename T>` + SFINAE / concepts | `template<type T : std::comparable>`, `if compile_time` | [Templates](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/compile-time/templates.md) |
| `static_assert`, `#error` | `compile_time check (c) else "message";` | [Checks](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/errors/checks.md) |
| macros, code generators | `compile_time` code, reflection, annotations | [Metaprogramming](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/compile-time/metaprogramming.md), [Annotations](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/compile-time/annotations.md) |
| `#include "util/log.h"` | `import util::log;` (a module is a `.edh` header + `.ed` source) | [Modules](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/organization/modules.md) |
| `T*`, `nullptr` | references, `std::option<T>`, smart pointers; `std::raw_ptr<T>` only in `unsafe` | [Raw pointers and `unsafe`](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/memory/raw-pointers-and-unsafe.md) |
| `std::vector`, `std::array`, `std::span` | `std::darray`, `std::array`, `std::span` | [Sequences](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/containers/sequences.md) |
| `std::unordered_map`, `std::map` | `std::hash_map`, `std::tree_map` | [Maps](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/containers/maps.md) |
| `std::string`, `std::string_view` | `std::string`, `std::str` | [Strings](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/text/strings.md) |
| `std::format`, `printf` | f-strings: `f"{x:.2}"`, `std::println`, `std::format` | [Formatting](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/text/formatting.md) |
| `std::thread`, `std::mutex` | `std::thread::spawn`, `std::mutex<T>` (owns its data); races are compile errors | [Threads](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/concurrency/threads.md) |
| CMake | `build.ed` | [Build system](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-system.md) |

The course's lesson 1 has a longer table of habits that become compile errors:
[course/01-basics](https://github.com/Mich-Dich/edax/blob/main/course/01-basics/README.md).

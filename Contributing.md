# Contributing

## Where things are

| Path | What |
|---|---|
| `compiler/include/edax/`, `compiler/src/` | `libedax`: lexer, parser, modules, resolver, type and ownership checkers, compile-time evaluator, LLVM backend and runtime, driver |
| `compiler/include/edax/diagnostic_codes.def` | every diagnostic code, in one table |
| `compiler/include/edax/token_kinds.def` | every token, keyword and operator (the VS Code grammar mirrors it) |
| `library/std/` | the standard library, in Edax |
| `docs/design/` | the design: **the reference, and the single source of truth** |
| `docs/compiler/` | implementation status and notes |
| `course/` | the course (language and `std/` tracks) and `check.py` |
| `example/` | example programs and their `build.ed` |
| `editors/vscode/` | the extension, LLDB formatters |
| `tests/` | unit, feature and action suites; `run_tests.py` |
| `bench/` | benchmarks against libstdc++, Abseil, Boost |

## Build and test

```bash
cmake -S . -B build -G Ninja && cmake --build build -j10
scripts/test.sh                     # all suites
scripts/test.sh --suite action      # one suite
scripts/test.sh render_graph        # filter by name
scripts/test.sh --update            # re-record golden files after an intended output change
python3 course/check.py --solutions # the course still matches the compiler
python3 course/check.py --examples
```

| Suite | Add a test when | Format |
|---|---|---|
| unit | changing compiler internals | `tests/unit/test_*.cpp` |
| feature | adding or changing a language rule | `tests/feature/<chapter>/*.ed` with `//~ error[E....]` on the lines that must fail |
| action | changing what `edaxc` prints or what a program does | `tests/action/**/name.ed` + `name.expected` (exit code, stdout, stderr) |

A test for something not implemented yet starts with `// XFAIL: reason`; it's reported but doesn't
fail the run. Details: [`docs/testing.md`](https://github.com/Mich-Dich/edax/blob/main/docs/testing.md).

The runner sets `EDAX_PANIC_EXIT=1` and turns core dumps off, so tests that panic on purpose exit
quietly. `EDAX_TEST_TIMEOUT` (seconds, default 20) is raised to 120 in CI for debug builds.

## Changing the standard library

- A new module is listed in `EDAX_STD_MODULES` in `compiler/CMakeLists.txt` (it is embedded into
  `edaxc`). A module that loads on demand also needs its trigger in `compiler/src/modules.cpp`.
- **Rebuild edaxc** after any change in `library/std`; the tests, the editor and installed copies all
  use the embedded library.
- Graphics and windowing tests run on lavapipe and Xvfb in CI; run them locally with
  `VK_KHRONOS_VALIDATION_VALIDATE_SYNC=1` to catch missing barriers.

## Code conventions

- A comment that explains a function, variable, template or type goes **in the header** (`.edh`), or,
  for a private member that only exists in the source, at its first declaration. Sources don't
  repeat it.
- Header and source spell parameter names and types the same way.
- Diagnostics: a new error gets a code in `diagnostic_codes.def` and an `edaxc explain` text; a
  message says what to write instead in a `note`, and fits on one screen.

## Documentation: what goes where

| Content | Home |
|---|---|
| How the language and library work, and why (rules, examples, rationale) | `docs/design/`, in the same change as the code |
| Not implemented yet | marked **Planned** on its page, and listed in `docs/compiler/spec-34-status.md` |
| Teaching | `course/` (checked by `check.py`) |
| Runnable showcases | `example/` |
| Setup, tooling, recipes, troubleshooting, FAQ, roadmap overview | this wiki |

The wiki never repeats design rules; it links to them. After moving or renaming a design page or a
heading, check the wiki's links (with the wiki cloned next to the repository):

```bash
git clone https://github.com/Mich-Dich/edax.wiki.git ../edax.wiki
python3 scripts/check_wiki_links.py ../edax.wiki
```

It reports every wiki link into the repository whose file or heading no longer exists, and every
link between wiki pages whose page is missing.

## CI

`.github/workflows/ci.yml` builds with Clang and GCC 14 in Debug with warnings as errors, and runs
all suites on Ubuntu 24.04 with LLVM 18 and lavapipe.

# Tooling

## edaxc at a glance

`edaxc --help` is the complete list; this is the same set grouped by what you are doing.

| Doing | Command |
|---|---|
| Run a file | `edaxc run file.ed [-- args]` (builds in a temporary directory) |
| Build a file | `edaxc build file.ed` → `build/<mode>/<name>` next to the file; `--mode=release`, `-o FILE` |
| Build a project | `edaxc build [targets]`, `edaxc run <target>`, `edaxc test [tests]` in a folder with `build.ed` |
| See a project | `edaxc build --list` (targets, modes, options) |
| Only check | `edaxc check file.ed` (silent, exit 0 when clean) |
| Understand an error | `edaxc explain E4020`, `edaxc explain` (all codes), `edaxc explain <warning-id>` |
| See what the compiler does for you | `edaxc insights file.ed` (allocations, drops, moves, copies, dynamic dispatch, checks; JSON) |
| See generated members | `edaxc expand file.ed <type>` (what the type's annotations add, written out) |
| Performance | `edaxc explain-checks file.ed` (which run-time checks survive optimization), `edaxc simd-report file.ed [function]`, `edaxc emit-llvm file.ed` |
| Packages | `edaxc package list\|fetch\|status\|update\|convert` |
| Assets | `edaxc pack <folder> <archive>` (for `std::filesystem::archive`, or `g.add_archive` in `build.ed`) |
| Graphics bindings | `edaxc registry vulkan` / `opengl` (the module edaxc generates from the Khronos registry) |
| Compiler internals | `edaxc lex`, `parse`, `symbols`, `typed`, `--stop-after=PHASE` |
| Editors | `edaxc complete`, `edaxc definition` (used by the VS Code extension) |

Useful options:

| Option | Effect |
|---|---|
| `--mode=debug\|development\|release\|release_with_debug_info\|<yours>` | build mode ([Build modes](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-modes.md)) |
| `-DNAME=VALUE` | an option of `build.ed` |
| `--root=DIR` | the project root (where `build.ed` and imports start) |
| `--modules=DIR`, `--mount=NAME=DIR` | module roots for a file checked on its own (normally read from the nearest `build.ed`) |
| `--error-limit=N`, `--diagnostic-format=short`, `--color=never` | diagnostic output |
| `--details=...`, `--progress=...`, `--no-log-file` | build console; everything is in `build/<mode>/.edax/logs/build.log` |
| `--warn=ID=off\|error\|on` | switch a declared warning, e.g. `--warn=std::relative_path=off` |
| `--target=PLATFORM`, `--cpu=LEVEL` | cross-compile, CPU level (`x86_64_v3`, `armv9`, ...) |
| `--profile-generate` | instrument for profile-guided builds |

Exit codes: 0 success, 1 errors in the input, 2 bad command line, 3 internal error; `run` returns the
program's own status (128 + signal if it crashed).

## VS Code

Install the extension from [`editors/vscode`](https://github.com/Mich-Dich/edax/blob/main/editors/vscode/README.md):

```bash
cd editors/vscode && npx @vscode/vsce package --allow-missing-repository
code --install-extension edax-language-$(node -p "require('./package.json').version").vsix
```

VS Code runs the **highest** installed version, so remove old copies first
(`code --list-extensions --show-versions | grep -i edax`).

What you get:

- **Highlighting** for `.ed` and `.edh`, f-strings included.
- **Suggestions** while typing and **go to definition** (Ctrl+click / F12), also into `std::`. Both
  work with unsaved changes and errors elsewhere in the program; they use the module roots of the
  nearest `build.ed`.
- **F5 debugging** through CodeLLDB: breakpoints, stepping that stays in your code, variables shown
  by content (`"text"`, `size=3`, `some(42)`). Debug a `build.ed` target with a launch configuration
  (`"type": "edax", "target": "app"`).
- **Code insights** (the eye button): allocations, drops, moves, large copies, dynamic dispatch and
  checks, shown inline.

**After changing `library/std`, rebuild edaxc**: the standard library is compiled into it, so
suggestions, go to definition and builds all use the library edaxc was built from.

## Debugging without VS Code

```bash
edaxc build app.ed                                   # debug mode has full debug info
lldb build/debug/app
(lldb) command script import editors/vscode/lldb/edax_formatters.py
(lldb) b app.ed:12
(lldb) run
```

`gdb` works too, without the formatters. Panics print the message, the source location and a stack
trace; [crash handling](https://github.com/Mich-Dich/edax/blob/main/course/std/10-crashes/README.md)
shows how to add a panic hook.

## Diagnostics

Every error has a code and fits on one screen, with a note that says what to write instead:

```text
error[E4020]: cannot assign to 'x': it is not mutable
   = note: declare it 'mut u32 x'
```

- `edaxc explain <code>` describes it; [`course/ERRORS.md`](https://github.com/Mich-Dich/edax/blob/main/course/ERRORS.md)
  adds the C++ habit behind the common ones.
- Libraries declare their own errors and warnings with checks
  ([Checks](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/errors/checks.md)); warnings
  have ids you can switch with `--warn`.
- How a build reports (the checklist, `build.log`, the error limit):
  [Build output](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-output.md).

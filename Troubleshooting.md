# Troubleshooting

Every diagnostic has a code: `edaxc explain <code>` describes it, and
[`course/ERRORS.md`](https://github.com/Mich-Dich/edax/blob/main/course/ERRORS.md) lists the common
ones with the C++ habit behind each. Below are the ones people hit first, then environment problems.

## Compile errors you'll meet in the first hour

| Message | Why | Fix |
|---|---|---|
| `E4020 cannot assign to 'x': it is not mutable` | variables are immutable by default | `mut u32 x = ...;` |
| `E4023 a mutable reference argument is marked with 'mut'` | the caller says when something it passes changes | `bump(mut counter);` |
| `E4001 this integer literal has no type` | `auto n = 5;`: a literal takes its context's type, and `auto` gives none | `u32 n = 5;` or `auto n = 5u32;` |
| `E4090 cast<i32> from 'u32' may lose data` | `cast<T>` is only for conversions that lose nothing | `cast::truncate<i32>`, `cast::saturate`, `cast::round` or `cast::checked` |
| `E5001 'o' has type 'options', which is not a copy type` | owning values aren't copied silently | `move o`, or `o.clone()` for a visible copy |
| `E4253 a list literal can't be 'std::darray<...>'` | a list literal is an `array` or a `span`; a `darray` allocates | `std::darray<T>::from([...])` |
| `E4010 expected 'std::span<T>', found 'std::darray<T>'` | containers don't turn into spans by themselves | `list.as_span()` |
| `E4010 expected 'std::string', found 'std::format_args'` | an f-string is a lazy format, not a string | `std::format(f"...")` for a `std::string`; `std::println(f"...")` takes it directly |
| `E4011 operands have different types: 'std::string' and 'std::static_str'` | comparing a `string` with a literal | `s.as_str() == "text"` |
| `E2029 '_' is not a value` | `std::ok(_)` | `std::ok()` for a `result<void, E>`; `_` is for patterns and `_ = expr;` |
| `'std' not imported` in a header | a `.edh` imports what it names, like any file | `import std;` at the top of the header |
| warning `std::relative_path` | `std::file::open("data.csv")` depends on the working directory | `std::filesystem::executable_dir() / "data.csv"`, or `std::filesystem::path::relative("data.csv")` if you mean it |

Errors inside a template show where each instance was asked for, from the inside out: read the last
note first, it's your line.

## Modules and projects

| Symptom | Fix |
|---|---|
| `cannot find module 'x::y'` | The message lists the file it looked for. Imports start at the target's `.modules` folder (default: the project folder), or at a mount if the first word is a mount's name. See [Projects and Builds](Projects-and-Builds) |
| A mount's name is also a folder of the target | That would make one import mean two files, so it's an error; rename the mount or the folder |
| Completion or go to definition doesn't find a project's modules | They use the nearest `build.ed` whose `.modules` folder holds the file. For a loose file use `--modules=DIR` / `--mount=NAME=DIR` |
| A change to `library/std` has no effect | The standard library is compiled into `edaxc`: rebuild it (and run `cmake --install` again if you installed it) |
| `build.ed` errors about global names | Everything in `build.ed` goes into `namespace build`, with `compile_time void build(mut std::build::graph& g)` inside it |

## Environment

| Symptom | Fix |
|---|---|
| CMake can't find LLVM | install `llvm-NN-dev` and `libzstd-dev`; pick a version with `-DEDAX_LLVM_VERSION=NN` or `-DLLVM_DIR=/usr/lib/llvm-NN/lib/cmake/llvm` |
| Programs don't link | Edax links with `cc`; install GCC or Clang, or set `EDAX_CC` / `--cc=` |
| Window or Vulkan programs fail to start | they need an X server (`Xvfb` works) and a Vulkan driver (`mesa-vulkan-drivers` for lavapipe). See [Graphics and Engines](Graphics-and-Engines#running-the-examples) |
| No validation messages | install `vulkan-validationlayers` and set `.validation = true` in the device options |
| Tests time out on a slow machine or a debug build | `EDAX_TEST_TIMEOUT=120 scripts/test.sh` (seconds per test, default 20) |
| The desktop shows "application crashed" popups during tests | the test runner sets `EDAX_PANIC_EXIT=1` and disables core dumps, so expected panics exit quietly; set the same when you run panicking programs in a loop yourself |
| VS Code still runs an old extension | it picks the highest installed version: uninstall the old ones (`code --list-extensions --show-versions \| grep -i edax`) |

Still stuck? Open an issue with the full output of `edaxc` and `edaxc --version`.

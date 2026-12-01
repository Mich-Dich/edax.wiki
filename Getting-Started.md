# Getting Started

Edax runs on **Linux** (x86-64, AArch64, RISC-V 64). Windows support is planned; macOS is not.

## 1. Build edaxc

You need:

| What | Notes |
|---|---|
| CMake ≥ 3.25, Ninja | Make works too |
| Clang 18+ or GCC 14+ | with `-std=c++2c` |
| LLVM 18, 19, 20 or 21 dev files | e.g. `llvm-20-dev` and `libzstd-dev`. `-DEDAX_LLVM_VERSION=21` or `-DLLVM_DIR=...` picks one |
| Python 3.10+ | tests and the course checker |
| `cc` (GCC or Clang) | links Edax programs; `EDAX_CC` or `--cc=` picks another |
| *optional:* X server, `libvulkan1`, a Vulkan driver, `vulkan-validationlayers` | for windowing, graphics and UI programs; `mesa-vulkan-drivers` gives lavapipe, a CPU Vulkan driver |

On Ubuntu 24.04:

```bash
sudo apt-get install cmake ninja-build clang llvm-18-dev libzstd-dev python3 \
                     libvulkan1 mesa-vulkan-drivers vulkan-validationlayers
git clone https://github.com/Mich-Dich/edax.git && cd edax
cmake -S . -B build -G Ninja && cmake --build build -j10
./build/compiler/edaxc --version
```

## 2. Install it (optional)

```bash
cmake --install build --prefix ~/.local     # edaxc in ~/.local/bin
```

With `~/.local/bin` on `PATH`, `edaxc` works from any folder. The install also puts the standard
library's source (for go to definition and debuggers) and the LLDB formatters in
`~/.local/share/edax`. Run it again after each rebuild; `xargs rm < build/install_manifest.txt`
removes it.

Then install the [VS Code extension](https://github.com/Mich-Dich/edax/blob/main/editors/vscode/README.md)
(see [Tooling](Tooling)).

## 3. A first program

`hello.ed`:

```edax
import std;

i32 main() {
    std::println("Hello from Edax!");
    return 0;
}
```

```bash
edaxc run hello.ed              # build in a temporary directory and run
edaxc build hello.ed            # -> build/debug/hello next to the file
edaxc check hello.ed            # only check: silent, exit 0 when clean
```

## 4. A first project

Anything bigger than one file gets a `build.ed`, a build script written in Edax:

```
hello_project/
├── build.ed
├── src/
│   ├── main.ed
│   └── text/
│       ├── banner.edh      the module's interface
│       └── banner.ed       its bodies
└── tests/
    └── banner_test.ed
```

`build.ed`:

```edax
import std;

namespace build {
    // A setting the code reads as build::greeting.value(); -Dgreeting=... changes it.
    compile_time std::build::setting<std::static_str> greeting = default;

    compile_time void build(mut std::build::graph& g) {
        std::static_str text = g.option(greeting, "Hello", "What the program says");

        // Module names start in src/: `import text::banner;` is src/text/banner.edh.
        std::build::target app = g.add_executable(std::build::edax_target{
            .name = "hello", .root = "src/main.ed", .modules = "src" });
        g.set(app, greeting, text);

        std::build::target tests = g.add_test(std::build::edax_target{
            .name = "banner_test", .root = "tests/banner_test.ed", .modules = "src" });
        g.set(tests, greeting, text);
    }
}
```

`src/text/banner.edh` (the header is the interface; its comments are the documentation):

```edax
import std;

namespace text {
    // `message` framed by a line of `=` as long as it.
    std::string banner(std::str message);
}
```

`src/text/banner.ed`:

```edax
import std;

namespace text {
    std::string banner(std::str message) {
        mut std::string line = default;
        for (usize i : 0..message.length()) { line.push('='); }
        return std::format(f"{line}\n{message}\n{line}");
    }
}
```

`src/main.ed`:

```edax
import std;
import text::banner;

i32 main() {
    std::string message = std::format(f"{build::greeting.value()}, Edax!");
    std::println(f"{text::banner(message.as_str())}");
    return 0;
}
```

`tests/banner_test.ed` (a test passes when `main` returns 0):

```edax
import std;
import text::banner;

i32 main() {
    run_time check (text::banner("ab").as_str() == "==\nab\n==") else "the frame is as long as the text";
    return 0;
}
```

```console
$ edaxc run hello
============
Hello, Edax!
============
$ edaxc run hello -Dgreeting=Servus
=============
Servus, Edax!
=============
$ edaxc test
PASS banner_test
1 of 1 tests passed
$ edaxc build --list                 # targets, modes and options
$ edaxc build --mode=release         # -> build/release/hello
```

More in [Projects and Builds](Projects-and-Builds).

## Next

- Coming from C++? Take the [course](https://github.com/Mich-Dich/edax/blob/main/course/README.md): see [Learning Edax](Learning-Edax).
- Look around the [example programs](https://github.com/Mich-Dich/edax/blob/main/example/README.md).
- Hit an error you don't understand? `edaxc explain <code>`, and [Troubleshooting](Troubleshooting).

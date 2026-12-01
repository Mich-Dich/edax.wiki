# Cookbook

Small complete programs for everyday tasks. Each one builds and runs as shown (`edaxc run file.ed -- args`).
For the rules behind them, follow the links; for bigger programs, see [the table at the end](#bigger-tasks).

## Read a file line by line, and handle errors

```edax
import std;

// Counts the lines and words of the files named on the command line.
std::result<void, std::io_error> count(std::str name) {
    mut std::file f = std::file::open(name)?;
    mut u64 lines = 0;
    mut u64 words = 0;
    for (std::str line : f.lines()) {
        lines += 1;
        for (std::str w : line.split(' ')) {
            if (!w.is_empty()) { words += 1; }
        }
    }
    std::println(f"{name}: {lines} lines, {words} words");
    return std::ok();
}

i32 main(std::span<std::str> args) {
    if (args.length() < 2) {
        std::eprintln("usage: words <file>...");
        return 2;
    }
    mut i32 status = 0;
    for (std::str name : args.slice(1, args.length())) {
        if (count(name) is std::error(e)) {
            std::eprintln(f"{name}: {e}");
            status = 1;
        }
    }
    return status;
}
```

```console
$ edaxc run words.ed -- notes.txt missing.txt
notes.txt: 27 lines, 87 words
missing.txt: not_found
```

- `?` returns the error to the caller; `std::ok()` is the success of a `result<void, E>`.
- A file closes when it is destroyed; there is no `close`.
- A string literal path like `std::file::open("data.csv")` gets a warning (it depends on the current
  directory): use `std::filesystem::executable_dir() / "data.csv"` or `path::relative(...)`.

[Files and environment](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/io/io.md) ·
[Error handling](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/errors/error-handling.md) ·
[Strings](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/text/strings.md)

## Parse the command line into a struct

```edax
import std;

@std::args::program{ .about = "Scales images." }
struct options {
    @std::args::positional{ .help = "the images to scale" }
    std::darray<std::string> images = default;

    @std::args::option{ .short_name = "s", .help = "the factor" }
    @std::args::range{ .min = 0.1, .max = 8.0 }
    f64 scale = 1.0;

    @std::args::flag{ .short_name = "v", .help = "say more (-vv: even more)" }
    u32 verbose = 0;
}

std::exit_code main(std::span<std::str> args) {
    options o = match (std::args::parse<options>(args)) {
        std::ok(o) => move o,
        std::error(e) => { return e.report(); },     // --help, --version or a wrong command line
    };
    for (std::string& image : o.images) {
        std::println(f"{image} x {o.scale}");
    }
    if (o.verbose > 0) { std::println(f"{o.images.length()} images"); }
    return std::exit_code::success;
}
```

```console
$ edaxc run resize.ed -- --help
Scales images.

usage: resize [options] [<images>...]

Arguments:
  <images>   the images to scale

Options:
  -s, --scale <n>   the factor [default: 1.0]
  -v, --verbose     say more (-vv: even more)
  -h, --help        Show this help
$ edaxc run resize.ed -- -s 20 a.png
error: --scale must be from 0.1 to 8.0, found 20.0
```

[Command-line arguments](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/io/args.md)
(subcommands, flattening, versions)

## Spread work over threads

```edax
import std;

i32 main() {
    std::thread_pool pool = std::thread_pool::make(std::thread_pool::options{ .threads = 4 });
    mut std::darray<f64> samples = default;
    for (u32 i : 0..100000) { samples.push(cast<f64>(i % 100) * 0.5); }
    // Chunks are summed on the pool's threads, then combined in a fixed order: same result every run.
    f64 sum = pool.reduce_chunks(samples.as_span(), 8192, 0.0,
        [](std::span<f64> part) {
            mut f64 s = 0.0;
            for (f64 v : part) { s += v; }
            return s;
        },
        [](f64 a, f64 b) { return a + b; });
    std::println(f"sum = {sum}");
    return 0;
}
```

Sharing something mutable between the lambdas without a `std::mutex` or an atomic is a compile error,
not a data race. [Thread pool](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/concurrency/thread-pool.md) ·
[Threads](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/concurrency/threads.md) ·
[Channels](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/concurrency/channels.md) ·
the worked example in [course lesson 10](https://github.com/Mich-Dich/edax/blob/main/course/10-concurrency/README.md)

## Bigger tasks

| Task | Look at |
|---|---|
| Parse text into tokens with errors as values | [`example/calculator.ed`](https://github.com/Mich-Dich/edax/blob/main/example/calculator.ed) |
| Read a CSV next to the executable and print a report | [`example/gradebook.ed`](https://github.com/Mich-Dich/edax/blob/main/example/gradebook.ed) |
| Classes, interfaces and smart pointers | [`example/zoo.ed`](https://github.com/Mich-Dich/edax/blob/main/example/zoo.ed) |
| Threads, channels, a mutex, the pool | [`example/concurrency.ed`](https://github.com/Mich-Dich/edax/blob/main/example/concurrency.ed) |
| Derive formatting/hashing, annotation-driven tables and commands | [`example/annotations.ed`](https://github.com/Mich-Dich/edax/blob/main/example/annotations.ed) |
| Call C, and be called from C | [`example/ffi.ed`](https://github.com/Mich-Dich/edax/blob/main/example/ffi.ed) |
| Read build settings and modes in code | [`example/build_info.ed`](https://github.com/Mich-Dich/edax/blob/main/example/build_info.ed) |
| Logging with sinks, levels and a status line | [course std lesson 9](https://github.com/Mich-Dich/edax/blob/main/course/std/09-logging/README.md) |
| A crash reporter with a panic hook | [course std lesson 10](https://github.com/Mich-Dich/edax/blob/main/course/std/10-crashes/README.md) |
| A generic serializer with reflection | [course std lesson 11](https://github.com/Mich-Dich/edax/blob/main/course/std/11-meta/README.md) |
| Windows, OpenGL and Vulkan | [`example/windowing/`](https://github.com/Mich-Dich/edax/tree/main/example/windowing) and [Graphics and Engines](Graphics-and-Engines) |
| A Vulkan renderer through the render graph | [`example/render_graph/`](https://github.com/Mich-Dich/edax/tree/main/example/render_graph) |
| A full editor UI (docking, node graph, inspector, tables) | [`example/editor/`](https://github.com/Mich-Dich/edax/tree/main/example/editor) |
| A plugin with hot reload | [course lesson 12](https://github.com/Mich-Dich/edax/blob/main/course/12-performance/README.md), [Dynamic libraries and plugins](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/system/dynamic-libraries.md) |

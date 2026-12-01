# FAQ

Short answers; each links to the design page whose **Rationale** section has the long one.

### Why does Edax look so much like C++?

So that what C++ developers know carries over, and the differences stand out. The places where a
C++ habit is a compile error are exactly the places Edax decided differently; the
[course](https://github.com/Mich-Dich/edax/blob/main/course/README.md) is built around them.

### What does "Edax" mean?

Latin for "devouring".

### Why no exceptions?

Every way a function can fail is in its signature (`std::result<T, E>`), `?` passes errors up in one
character, and bugs panic. No hidden control flow also means the optimizer knows more.
[Error handling](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/errors/error-handling.md)

### Why no macros?

Checks (custom compile errors and warnings), annotations and compile-time code do the same jobs typed,
checked, and with normal error messages.
[Metaprogramming](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/compile-time/metaprogramming.md) ·
[Annotations](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/compile-time/annotations.md) ·
[Checks](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/errors/checks.md)

### Why is everything immutable by default, and why `mut` at the call?

Most values never change; the few that do should be visible, both where they're declared and where
they're handed to something that changes them.
[Variables](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/basics/variables.md) ·
[Ownership and references](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/memory/ownership-and-references.md)

### Does checked arithmetic make it slow?

Overflow and bounds checks panic instead of being undefined, and the optimizer removes the ones it can
prove never fail. `edaxc explain-checks` shows which survive; `+%` and the `cast::` spellings opt out
where you mean it. The safety rules (no aliasing `mut` references, no exceptions) are also facts the
optimizer uses. [Performance](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/performance/performance.md)

### How is this different from Rust?

Edax shares the goal of no undefined behaviour in safe code, but keeps C++'s shape: classes,
inheritance with `open`, templates, headers. It avoids lifetime annotations by making references
second-class (they can't be stored in ordinary types) and borrows field-precise, with view types for
the cases that need a stored reference.
[Ownership and references](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/memory/ownership-and-references.md)

### Is there a garbage collector?

No: ownership and destructors. An opt-in collector is a possible far-future idea, listed in
[OPEN_QUESTIONS](https://github.com/Mich-Dich/edax/blob/main/docs/design/OPEN_QUESTIONS.md).

### Can I use my C and C++ libraries?

Yes: C headers become modules (`g.import_c_headers`), C++ classes are wrapped through generated C
wrappers (`g.wrap_cpp`), and CMake projects come in as packages.
[C and C++ interop](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/interop/c-interop.md) ·
[Packages](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/packages.md)

### Why is the standard library compiled into edaxc?

One binary is the whole toolchain, and the library always matches the compiler that checks it. The
installed sources are only for go to definition and debuggers. The flip side: rebuild edaxc after
changing `library/std`.

### Windows? macOS?

Windows is planned (COFF/PDB output, a Windows layer under std, a Win32 windowing backend). macOS is not planned.
See [Status and Roadmap](Status-and-Roadmap).

### Why is the build script written in Edax?

So there's one language to learn, build logic can be imported and reused like any code, and settings
reach the program as typed compile-time constants.
[Build system](https://github.com/Mich-Dich/edax/blob/main/docs/design/build/build-system.md)

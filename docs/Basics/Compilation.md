[go back](../../README.md)

# Compilation Process & Libraries

Contents
- [Compilation Steps - From Source Code to Machine Code](#compilation-steps---from-source-code-to-machine-code)
- [Understanding the Pipeline: Multi-File Project Walkthrough](#understanding-the-pipeline-multi-file-project-walkthrough)
    - [1. Do You Have to Tell the Compiler About the Other Files?](#1-do-you-have-to-tell-the-compiler-about-the-other-files)
    - [2. Step-by-Step Through the Pipeline](#2-step-by-step-through-the-pipeline)
    - [3. Practical Mental Check Before You Edit Code](#3-practical-mental-check-before-you-edit-code)
    - [4. Where Static Libraries (.a / .lib) Enter](#4-where-static-libraries-a--lib-enter)
    - [5. Where Dynamic / Shared Libraries (.so, .dylib, .dll) Enter](#5-where-dynamic--shared-libraries-so-dylib-dll-enter)
    - [6. Static & Dynamic Library Side-by-Side Summary](#6-static--dynamic-library-side-by-side-summary)
- [How to compile C++ Code in practise](#how-to-compile-c-code-in-practise)
- [External Libraries](#external-libraries)
    - [Types of external Libraries](#types-of-external-libraries)
    - [How they work into the compilation process](#how-they-work-into-the-compilation-process)
- [How to use extenal libraries](#how-to-use-extenal-libraries)
- [How to create your own libraries](#how-to-create-your-own-libraries)


> To see more details on how you compile your C++ code, please checkout [the setup guide document](./Installation_Setup_Execution.md).

<br><br>

---

### Compilation Steps - From Source Code to Machine Code

<br>

Compiling source code (plain, human-readable text in `.cpp` and `.h`/`.hpp` files) is a remarkably deep engineering problem. Even after building a custom WASM compiler in Python during a university course, it is normal to feel like you only scratched the surface. Behind the single word **compiler** sits a pipeline of distinct stages (and often separate tools/binaries) that turns C++ syntax (rules like ending statements with `;` or declaring functions and types) into an executable binary your operating system can run.

Understanding this pipeline isn't just academic trivia. It shapes how you design code in practice: how external libraries integrate, how **meta-programming** (code evaluated or generated at compile time) behaves, why header files exist, and the **One Definition Rule (ODR)**, what you can declare vs. define, where, and how many times. Fortunately, you don't need compiler-internals mastery on day one; a solid mental model of the stages gets you most of the way there.

| Phase | Name | What Actually Happens |
| --- | --- | --- |
| 1. | **Preprocessor** | Runs textual transformations before C++ parsing: expands `#include` directives (effectively pasting header contents into the file), evaluates macros (`#define`) and conditional compilation (`#ifdef`), and strips comments. |
| 2. | **Lexer & Parser** | **Lexer (tokenizer)** turns raw characters into tokens (identifiers, literals like `"Hey"`, operators, punctuation) while ignoring insignificant whitespace. **Parser** builds an Abstract Syntax Tree (AST) representing the grammatical structure. |
| 3. | **Semantic Analysis (C++ Semantics)** | Checks types, resolves names/scopes, performs overload resolution, validates access rules, and handles template instantiation (generating concrete specializations for the types actually used). Note: templates are blueprints, not runtime values, and compile-time objects only exist as *types/layouts* unless `constexpr`/static data is materialized. |
| 4. | **Intermediate Representation (IR)** | Lowers the AST into a compiler-specific IR (e.g., LLVM IR or GCC GIMPLE) that is mostly target-independent, enabling high- and mid-level optimizations (inlining, constant folding, dead-code elimination, loop transforms). |
| 5. | **Code Generation (Backend)** | Maps IR to target-specific machine instructions (instruction selection, scheduling, register allocation), applies low-level optimizations, and emits assembly (`.s`). |
| 6. | **Assembling (Object Files)** | The **assembler** encodes assembly into relocatable binary machine code, **object files** (`.o` on Unix/macOS, `.obj` on Windows), with symbol tables and relocation entries. <!-- **Static libraries** (`.a`/`.lib`) are *not* produced here; they are archives of object files bundled later by an archiver (`ar` / `lib`). --> | 
| 7. | **Linking** | The **linker** stitches object files together, resolves cross-file symbol references, pulls needed members from static libraries, records dynamic library dependencies (`.so`, `.dylib`, `.dll`), applies relocations, and emits the final executable or shared library. |

<br>

> Clarifying the Two Question Marks in Your Draft
> <br>
> * **Static libraries vs. object files:** Think of a `.o`/`.obj` file as one compiled `.cpp` unit, and a static library (`.a`/`.lib`) as a `.zip`-like bundle of `.o`/`.obj` files (plus an index) created with a tool like `ar` or `lib`.
> * **Debug info ("which exactly?"):** Debug info isn't bolted on solely in Phase 6, the compiler emits it across compilation and the linker preserves/merges it. In practice it includes:
> * **Line tables:** mapping machine addresses back to `file.cpp:line` (for breakpoints and stack traces).
> * **Symbol & type metadata:** variable names, function signatures, struct/class layouts, and member offsets.
> * **Frame/unwind info:** how to walk the call stack during crashes or exceptions.
> * **Formats:** **DWARF** (typically embedded in ELF/Mach-O or `.dSYM` on Linux/macOS) and **PDB** (separate database file on Windows/MSVC).


<br><br>

---

### Understanding the Pipeline: Multi-File Project Walkthrough

<br>

Suppose your project has four files:

* `math_utils.h` — declares `int add(int a, int b);`
* `math_utils.cpp` — defines `int add(int a, int b) { return a + b; }`
* `logger.h` — declares `void log_msg(const char* msg);`
* `main.cpp` — `#include "math_utils.h"`, `#include "logger.h"`, calls `add()` and `log_msg()`

#### 1. Do You Have to Tell the Compiler About the Other Files?

**Yes, in two different ways:**

1. **In code (for the compiler):** Each `.cpp` file is compiled independently as its own **translation unit (TU)**. When compiling `main.cpp`, the compiler does *not* automatically open `math_utils.cpp`. It only knows `add` exists because `#include "math_utils.h"` gave it a declaration.
2. **In the build system / CLI (for the driver & linker):** You must pass all `.cpp` files (and any libraries/include paths) to your build tool (CMake, Make, Ninja) or compiler driver so every TU gets compiled and handed to the linker.


#### 2. Step-by-Step Through the Pipeline

* **Per-translation-unit compilation (Phases 1–6, parallelizable):**
* **TU 1 (`main.cpp`):** The preprocessor expands `math_utils.h` and `logger.h` into a single virtual source stream. Lexing, parsing, semantic checks, IR, codegen, and assembling produce `main.o`. Notice `main.o` contains an **undefined symbol** reference to `add` (and `log_msg`), it trusts the linker to fill in the address later.
* **TU 2 (`math_utils.cpp`):** Independently preprocessed, parsed, optimized, and assembled into `math_utils.o`, which exports a **defined symbol** for `add`.
* **Unused `logger.cpp` (if not included in the build):** Never enters the pipeline at all. If you *do* pass it to the linker with no definition of `log_msg`, linking fails with an *undefined reference* / *unresolved external symbol* error.


* **Header-only & template nuances:**
    * If a template lives in `math_utils.h`, every `.cpp` that instantiates `foo<int>()` generates its own copy in its `.o` file; the linker deduplicates/merges compatible definitions (or errors if two TUs define the same non-inline function differently, an ODR violation).
    * Include guards (`#ifndef` / `#pragma once`) prevent a single TU from pasting the same header twice during Phase 1.


* **Linking (Phase 7):**
    * The linker reads `main.o` and `math_utils.o` (plus any `-l` / static archives), matches `main.o`'s undefined `add` to `math_utils.o`'s defined `add`, patches call sites with final addresses (or PLT/GOT indirection for shared libraries), and writes `app`.



#### 3. Practical Mental Check Before You Edit Code

* **Changed a `.cpp` file?** Only that TU needs to recompile (Phases 1–6), followed by re-linking (Phase 7).
* **Changed a `.h`/`.hpp` file?** Every `.cpp` that includes it (transitively) must recompile, then re-link, which is why keeping headers lean and using forward declarations speeds up builds.
* **Linker error, not compiler error?** Your syntax and types passed Phases 1–3, so check missing `.cpp` files in CMake/build targets, mismatched signatures/namespaces, or missing library flags.



#### 4. Where Static Libraries (`.a` / `.lib`) Enter

A static library is built *before* your app links, usually by compiling several `.cpp` files into `.o`/`.obj` files and packing them into an archive (`ar rcs libfoo.a a.o b.o` or `lib.exe`).

* **At compile time (headers only):** Your `.cpp` includes `foo.h` so the compiler knows the types and function signatures. The `.a`/`.lib` file itself is not read during Phases 1–6.
* **At link time (selective extraction):** When linking `app`, the linker checks which **undefined symbols** `main.o` still needs. If `libfoo.a` contains an object member that defines `foo()`, the linker **copies only that needed object member** into `app`. Unused members of the archive are ignored.
* **At runtime (already inside):** Nothing extra happens at startup because the machine code and relocations were already baked into `app`.



#### 5. Where Dynamic / Shared Libraries (`.so`, `.dylib`, `.dll`) Enter

Dynamic libraries are separate binaries with their own exports, relocations, and symbol tables.

* **At compile time (headers only):** Same as static libraries—`bar.h` satisfies the compiler.
* **At link time (recording a contract, not copying code):**
* On **Linux/macOS**, the linker reads `libbar.so` / `libbar.dylib` directly to verify that the symbols you called exist, and records the library name (`DT_NEEDED` / load command) plus stub/import metadata in `app`.
* On **Windows (MSVC)**, you usually link against an **import library** (`.lib`) that acts as a directory of exported symbols for `bar.dll`; the actual code stays in `bar.dll`.

<br>

* **At load time (OS loader / dynamic linker):** When you launch `app`, the OS loader (`ld.so`, `dyld`, or Windows loader) finds `bar.dll`/`.so`/`.dylib` (via `PATH`, `LD_LIBRARY_PATH`, `RPATH`, `@rpath`, etc.), maps it into memory, applies base/relocation fixups, and wires up calls—typically through indirection tables like **PLT/GOT** on ELF or the **IAT** on PE/COFF.
* **At runtime (lazy binding or explicit loading):** Symbols can be resolved on first call (if lazy binding is enabled), and plugins can even bypass link-time wiring completely using `dlopen`/`dlsym` or `LoadLibrary`/`GetProcAddress`.



#### 6. Static & Dynamic Library Side-by-Side Summary

| Stage | Static Library (`.a` / `.lib`) | Dynamic Library (`.so` / `.dylib` / `.dll`) |
| --- | --- | --- |
| **Headers (Phases 1–3)** | Supplies declarations | Supplies declarations |
| **Object build (Phases 4–6)** | Created *from* `.o`/`.obj` via archiver | Built as its own shared binary (often PIC/PIE on Unix) |
| **Link time (Phase 7)** | Extracts needed `.o` members into output | Checks exports; records dependency (or links import `.lib`) |
| **Startup / Load time** | No extra step | OS loader locates, maps, and resolves symbols |
| **Updates & size** | Larger binary; requires relinking to update | Smaller app binary; can patch library without relinking (ABI-compatible) |

<br><br>

> **One Subtle Catch: Order & Transitive Dependencies** <br>
> Static linkers are famously order-sensitive on Unix-like toolchains: if `main.o` needs `foo()` from `libfoo.a`, and `foo()` needs `bar()` from `libbar.a`, listing `-lbar -lfoo` in the wrong order can still fail unless grouped (e.g., `--start-group ... --end-group` or modern LLD/ld64 handling). Dynamic libraries generally carry their own dependency metadata, so transitive resolution is usually smoother—until a version mismatch or missing search path hits at startup.


<br><br>

---

### How to compile C++ Code in practise

<br>

In the real world you basically have three ways to compile a C++ project. For a single file while learning or testing a quick idea you just call the compiler directly in the terminal. For anything with two or more files you almost always switch to a build system like CMake, which generates the actual build instructions for Make, Ninja, or Visual Studio so you do not have to type giant commands by hand.

If you compile directly with `g++` or `clang++`, the shortest command for a multi file project looks like this:

```bash
g++ -std=c++20 -Wall -Wextra -Iinclude src/main.cpp src/math_utils.cpp -o app

```

The `-std=c++20` flag sets the C++ standard, `-Wall -Wextra` turns on helpful warnings, `-Iinclude` tells the preprocessor where to look for header files, and `-o app` names the final executable. You can also split compiling and linking into separate steps by adding `-c`, which gives you `.o` object files first and lets you link them together afterwards.

With CMake you describe your project once in a `CMakeLists.txt` file:

```cmake
cmake_minimum_required(VERSION 3.16)
project(MyApp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(app src/main.cpp src/math_utils.cpp)
target_include_directories(app PRIVATE include)

```

Then you configure and build from the terminal:

```bash
cmake -B build
cmake --build build

```

When you later change only `src/math_utils.cpp`, CMake knows that `src/main.cpp` does not need to be compiled again. It only recompiles the changed translation unit and runs the linker at the end.




<br><br>

---

### External Libraries

<br>

#### Types of external Libraries

At the end of the day almost every C++ library starts as source code written by someone else, just packaged in a different form so you can consume it without rewriting everything. And no, CMake is not the only way to export or import C++ projects. You can use raw compiler flags, Makefiles, Meson, Bazel, or package managers like vcpkg and Conan. CMake is simply the most common standard in the C++ ecosystem.

Here are the main forms you will run into:

* **Header only libraries:** Everything lives inside `.h` or `.hpp` files, often because the code uses templates or `inline` functions. There is no `.cpp` file to compile and no binary to link. You just drop the headers into your include path and use them. Examples are `nlohmann/json` or `glm`.
* **Local source files:** You copy the library's `.h` and `.cpp` files directly into your project folder, sometimes called vendoring, and compile them right alongside your own code. They are literally just part of your normal build.
* **Static libraries:** Precompiled archives of `.o` or `.obj` object files bundled into a `.a` file on Linux and macOS or a `.lib` file on Windows. You do not compile the library's source code anymore. The linker copies only the object members you actually use straight into your final executable.
* **Dynamic or shared libraries:** Precompiled binary files with extensions like `.so`, `.dylib`, or `.dll`. They stay separate from your executable and are loaded into memory by the operating system when your program starts.
* **CMake projects and packages:** Not really a different binary format, more a wrapper around one of the types above. A library author ships a `CMakeLists.txt` or a prebuilt CMake config file so you can pull it in with one or two lines and CMake automatically sets up the include paths, compiler flags, and link targets for you.

So the relation between them is pretty straightforward. Header only and vendored source files give you raw C++ text that your compiler compiles from scratch. Static and dynamic libraries are already past Phase 6 and hand you finished machine code instead.



<br><br>

#### How they work into the compilation process

Every external library enters your pipeline at the exact point that matches its format:

* **Phase 1 to 3:** No matter what type of library you use, the compiler always needs the header files first. Without `#include`, your code does not even know what functions or classes exist.
* **Phase 4 to 6:** If you use a header only library or vendored `.cpp` files, their code goes through your own compiler right here and becomes part of your `.o` object files. If you use a precompiled static or dynamic library, Phases 4 to 6 were already done by whoever built that library. Your compiler skips right over its implementation.
* **Phase 7:** The linker checks every unresolved symbol in your `.o` files. For a static library it extracts the matching object code from the `.a` or `.lib` archive and bakes it into your executable. For a dynamic library it checks that the symbol exists in the `.so`, `.dylib`, or import `.lib` and writes a note into your binary saying it needs that shared file at startup.
* **Load time:** Only dynamic libraries show up here. When you start your executable, the OS loader finds the `.so`, `.dylib`, or `.dll` file, maps it into memory, and wires up the function calls.


> For static and dynamic libraries you can find more details at [4. Where Static Libraries (.a / .lib) Enter](#4-where-static-libraries-a--lib-enter), [5. Where Dynamic / Shared Libraries (.so, .dylib, .dll) Enter](#5-where-dynamic--shared-libraries-so-dylib-dll-enter), [6. Static & Dynamic Library Side-by-Side Summary](#6-static--dynamic-library-side-by-side-summary).

<br><br>

---

### How to use extenal libraries

<br>

How you import an external library depends on how it is delivered to you.

**1. Header only or vendored source files**

Put the files in a folder like `external/mylib/`. Tell the compiler where the headers are with `-Iexternal/mylib/include` or `target_include_directories` in CMake. If the library also has `.cpp` files, add those `.cpp` files to your compile command or `add_executable` list so they get compiled and linked too.

**2. Precompiled static or dynamic libraries**

When someone gives you a prebuilt library you normally receive two things: an `include` folder with headers and a `lib` folder with the `.a`, `.lib`, `.so`, or `.dll` files. On the command line you pass three flags:

```bash
g++ src/main.cpp -Iexternal/mylib/include -Lexternal/mylib/lib -lmylib -o app

```

`-I` tells the preprocessor where the headers are. `-L` tells the linker which folder holds the library binaries. `-l` gives the library name without the `lib` prefix and file extension, so `-lmylib` matches `libmylib.a` or `libmylib.so`. If it is a dynamic library, make sure the `.dll`, `.so`, or `.dylib` can actually be found when you run `app`, for example by placing it next to the executable on Windows or configuring `RPATH` on Linux and macOS.

**3. With CMake and FetchContent or find_package**

If a library is already installed on your system or via a package manager like vcpkg or Conan, you use `find_package`:

```cmake
find_package(fmt REQUIRED)
target_link_libraries(app PRIVATE fmt::fmt)

```

If you want CMake to download and build a library from Git automatically, `FetchContent` is the standard way:

```cmake
include(FetchContent)
FetchContent_Declare(
    fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG 11.0.2
)
FetchContent_MakeAvailable(fmt)

target_link_libraries(app PRIVATE fmt::fmt)

```

Using `target_link_libraries` with modern CMake targets automatically adds both the include directories and the library binary to your app, so you do not have to wire `-I`, `-L`, and `-l` by hand.



<br><br>

---

### How to create your own libraries

<br>


Creating your own library is mostly about keeping the public interface clean and separating it from the internal implementation.

**1. Structure your files**

Put public headers that users are allowed to include into `include/mylib/`. Put your `.cpp` files and any private helper headers into `src/`. That way users never accidentally depend on your internal helpers.

**2. Always use a namespace**

Yes, namespacing is very important in C++. If you put a function called `init()` or a class called `Logger` into the global namespace, it will collide with other libraries sooner or later. Wrapping everything in your own namespace like `namespace mylib { ... }` avoids that problem completely.

**3. Write clean headers with include guards**

Every public header should start with `#pragma once` or classic `#ifndef` include guards so including it multiple times in one translation unit never breaks compilation. Also include everything the header itself needs so it compiles standalone.

**4. Build it as a static or shared library**

In CMake you only need `add_library` instead of `add_executable`:

```cmake
cmake_minimum_required(VERSION 3.16)
project(mylib LANGUAGES CXX)

add_library(mylib STATIC src/math_utils.cpp)
target_include_directories(mylib PUBLIC include)

```

Change `STATIC` to `SHARED` if you want a dynamic library instead. Notice the keyword `PUBLIC` in `target_include_directories`: it tells CMake that both `mylib` itself and anyone who links against `mylib` should get the `include` folder automatically.

On Windows, if you build a `SHARED` DLL with MSVC, you also have to mark which symbols should be exported using `__declspec(dllexport)` when building the library and `__declspec(dllimport)` when consuming it. Most projects wrap that in a small macro so the code still builds cleanly on Linux and macOS.

**5. Document it**

Documentation matters a lot once anyone other than you uses the library. Even a short `README.md` with a build command, a minimal code example, and doc comments directly above your public functions and classes saves users from having to read your `.cpp` files just to figure out what a function expects or returns.

<br>























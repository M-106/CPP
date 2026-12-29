[go back](../../README.md)

# Installation & Setup

Contents
- Windows
    - [Overview of C++ Setup Options [WINDOWS]](#overview-of-c-setup-options-windows)
    - [GNU Compiler Collection (MSYS2 / MinGW-w64)](#gnu-compiler-collection-msys2--mingw-w64)
    - [Clang / LLVM (Lightweight CLI via winget)](#clang--llvm-lightweight-cli-via-winget)
    - [CMake, Ninja & Make on Windows](#cmake-ninja--make-on-windows)
    - [Linux-VSCode-Setup via Docker Container](#linux-vscode-setup-via-docker-container)
    - [Compilation via Docker Container](#compilation-via-docker-container)
    - [Installation via Visual Studio (Windows)](#installation-via-visual-studio-windows)
- Linux (Ubuntu)
    - [Overview of C++ Setup Options [Linux]](#overview-of-c-setup-options-linux)
    - [CMake with GCC or Clang (Recommended)](#cmake-with-gcc-or-clang-recommended)
    - [GNU Compiler Collection](#gnu-compiler-collection)
    - [Clang](#clang)
    - [CMake in (a bit) more detail](#cmake-in-a-bit-more-detail)
    - [CMake with Ninja](#cmake-with-ninja)
    - [Make (without CMake)](#make-without-cmake)





<br><br>

---

### Overview of C++ Setup Options [WINDOWS]

<br>

On Windows, C++ setup is slightly less uniform than on Linux because there is no single system package manager out of the box—you typically combine **winget** (for installers), **MSYS2** (for `pacman`-managed GCC/LLVM/build tools), or **Visual Studio Installer** (for MSVC). In practice, you choose both a **compiler/ABI** and a **build system / generator**.

<br>

**Compiler & Toolchain Options:**

| Option | ABI / Runtime | Best For | Trade-offs |
| :--- | :--- | :--- | :--- |
| **MSVC** (Visual Studio / Build Tools) | MSVC ABI (UCRT) | Native Windows apps, games, Unreal/DirectX, debugging in VS | Windows-only; large installation footprint |
| **MSYS2 MinGW-w64 (UCRT64)** | MinGW / UCRT | Cross-platform CLI/library work with `g++`, `gdb`, `ninja` | Separate shell/PATH conventions from native CMD/PowerShell |
| **Clang / LLVM on Windows** | MSVC or MinGW ABI | Fast diagnostics, sanitizers, `clangd` / `clang-tidy` | Requires careful ABI matching when linking 3rd-party libs |

<br><br>

**Build System & Generator Options:**

| Option | Role | Best For | Trade-offs |
| :--- | :--- | :--- | :--- |
| **CMake** (with Ninja or VS generator) | Meta-build system | Small-to-large projects, IDE integration, `FetchContent` | Extra `CMakeLists.txt` / preset setup |
| **Ninja** | Fast build backend | Incremental builds via CMake (`-G Ninja`) | Rarely hand-written directly |
| **Make** (`mingw32-make` / MSYS `make`) | Task/build runner | Small scripts, legacy Makefiles | Manual dependency tracking scales poorly |
| **Direct compiler invocation** (`g++`, `clang++`, `cl`) | Compiler driver | Single-file snippets and quick checks | Doesn't scale for multi-target projects |

<br>

> **Rule of thumb:** Pick **one ABI per project** (MSVC or UCRT64 MinGW) and do not mix `.lib`/`.a` artifacts compiled by different toolchains. For new multi-file projects, prefer **CMake** with explicit source lists over `file(GLOB)`.



<br><br>

---

### GNU Compiler Collection (MSYS2 / MinGW-w64)

<br>

On Windows, the maintained way to use GCC is **MSYS2** with **MinGW-w64** (`UCRT64`). Do **not** use the legacy SourceForge MinGW installer.

<br><br>

**Installation**

1. Download and run the installer from [MSYS2](https://www.msys2.org/) (or install via `winget install MSYS2.MSYS2`).
2. Follow the installer prompts and launch the **MSYS2 UCRT64** terminal.

<br><br>

**Open the Right Shell**

MSYS2 provides multiple environments (`UCRT64`, `MINGW64`, `CLANG64`, `MSYS`). For modern 64-bit Windows C++ development, use **UCRT64**.

```bash
echo "$MSYSTEM"

```


<br><br>


**Install GCC, CMake, Ninja & Tooling**

```bash
pacman -Syu
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain \
  mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja \
  mingw-w64-ucrt-x86_64-gdb mingw-w64-ucrt-x86_64-ccache

```

Optional — if you need Make inside UCRT64:

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-make

```


<br><br>


**Verify Version & Packages**

```bash
g++ --version
which g++
cmake --version
ninja --version
pacman -Q | grep -E 'gcc|cmake|ninja'

```

Browse repository packages at [MSYS2 Packages](https://packages.msys2.org/packages/) (filter by `ucrt64`).


<br><br>


**Usage**

```bash
# Single file
g++ -std=c++20 -O2 -Wall -Wextra -Wpedantic main.cpp -o main.exe
./main.exe

# Multi-file with sanitizers (UCRT64)
g++ -std=c++20 -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer src/main.cpp src/math.cpp -o app_san.exe

```


<br><br>

---

### Clang / LLVM (Lightweight CLI via winget)

<br>

If you want a lean Windows CLI setup without MSYS2 or the full Visual Studio IDE, you can install **LLVM/Clang**, **CMake**, and **Ninja** directly via `winget`.

<br><br>

**Installation (PowerShell)**

```powershell
winget install LLVM.LLVM Kitware.CMake Ninja-build.Ninja
```

Restart your terminal afterward so the updated `PATH` takes effect.


<br><br>

**Verify Version**

```powershell
clang++ --version
cmake --version
ninja --version
```

<br><br>

**Minimal Example (PowerShell)**

```powershell
mkdir demo\src; cd demo

@'
#include <iostream>
int main() { std::cout << "ok\n"; }
'@ | Out-File -Encoding utf8 src\main.cpp

@'
cmake_minimum_required(VERSION 3.25)
project(demo LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 23)
add_executable(app src/main.cpp)
'@ | Out-File -Encoding utf8 CMakeLists.txt

cmake -S . -B build -G Ninja -DCMAKE_CXX_COMPILER=clang++
cmake --build build
.\build\app.exe
```

> Note on linking: Depending on your setup, Clang/LLD on Windows links against the Windows SDK / MSVC libraries. If the linker reports missing system libraries or headers, the Windows SDK / MSVC Build Tools are usually missing—in that case, install the Desktop development with C++ workload via the Visual Studio Installer (or Build Tools) for a more robust setup.



<br><br>

---

### CMake, Ninja & Make on Windows

<br>

Using **CMake** lets you keep the same project layout across Windows, Linux, and CI while switching generators (`Ninja`, `MinGW Makefiles`, or Visual Studio).


<br><br>


**Small Project (Single Executable)**

```bash
mkdir -p ~/src/win_demo/src && cd ~/src/win_demo

cat << 'EOF' > src/main.cpp
#include <iostream>
int main() { std::cout << "Hello Windows C++!" << '\n'; }
EOF

cat << 'EOF' > CMakeLists.txt
cmake_minimum_required(VERSION 3.25)
project(win_demo LANGUAGES CXX)

add_executable(app src/main.cpp)
target_compile_features(app PRIVATE cxx_std_23)
target_compile_options(app PRIVATE -Wall -Wextra -Wpedantic)
EOF

cmake -S . -B build/ninja -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build/ninja --parallel
./build/ninja/app.exe

```


<br><br>


**Large Project Layout (Libraries, Headers, Tests, Presets)**

```text
project_root/
├── CMakeLists.txt
├── CMakePresets.json
├── include/mylib/
│   └── math.hpp
├── src/
│   ├── main.cpp
│   └── lib/
│       ├── CMakeLists.txt
│       └── math.cpp
└── tests/
    ├── CMakeLists.txt
    └── test_math.cpp

```


<br><br>


**Modular `CMakeLists.txt` & Dependencies**

```cmake
cmake_minimum_required(VERSION 3.25)
project(big_app VERSION 0.1.0 LANGUAGES CXX)

option(BUILD_TESTING "Build tests" ON)

add_subdirectory(src/lib)

add_executable(big_app src/main.cpp)
target_link_libraries(big_app PRIVATE mylib::math)
target_compile_features(big_app PRIVATE cxx_std_20)

if(MSVC)
  target_compile_options(big_app PRIVATE /W4 /permissive-)
else()
  target_compile_options(big_app PRIVATE -Wall -Wextra -Wpedantic)
endif()

if(BUILD_TESTING)
  enable_testing()
  add_subdirectory(tests)
endif()

```

`src/lib/CMakeLists.txt`:

```cmake
add_library(math STATIC math.cpp)
add_library(mylib::math ALIAS math)

target_include_directories(math
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/../../include>
)
target_compile_features(math PUBLIC cxx_std_20)

```





**Ninja vs. Make Commands**

```bash
# Ninja (recommended for fast incremental builds)
cmake -S . -B build/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build/debug --parallel
ctest --test-dir build/debug --output-on-failure

# Make (alternative generator in MSYS2 UCRT64)
cmake -S . -B build/make -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build/make --parallel

# Clean a single build directory without touching source files
rm -rf build/debug

```


<br><br>

---

### Linux-VSCode-Setup via Docker Container

<br>

On every platform you can start an Ubuntu container and access the container via VSCode (install `Dev Containers Extension`) and therefore you can code C++ in Linux.


1. First you need to create an Image (a virtual environment) from which containers can be started. For that create a file name `Dockfile` (recommended) or `anyname.Dockerfile` or `Dockerfile.anyname`.
    And write this into the file:
    ```docker
    FROM ubuntu:22.04
    
    # Updates & Compiler
    RUN apt-get update && \
        DEBIAN_FRONTEND=noninteractive apt-get install -y \
        build-essential \
        clang \
        cmake \
        ninja-build \
        gdb \
        gcc \
        g++ \
        clang-tidy \
        libgtest-dev \
        libbenchmark-dev \
        git \
        && rm -rf /var/lib/apt/lists/*
    ```
2. Next you have to build the Image. For that open the powershell or the shell in Docker Desktop (in the right bottom) and write:
    ```bash
    docker build -t cpp-dev .
    ```
3. Now you can run/start a new container. This can be typed into any bash/Powershell or again in the shell from Docker Desktop (in the right bottom):
    ```docker
    cd D:\Users\Tobia\cpp-project && D:
    docker run -it --rm -v .:/workspace -v C:\Users\Tobia\external-libs\myLib:/external/myLib -w /workspace cpp-dev bash
    ```
    Now you can open VSCode and open your container with navigating to the container section in VSCode and then clicking on the running container -> something like "Attaching in VSCode Window" and then opening the `workspace` folder.

   > You might want (re-)install VSCode extensions in this remote container connection (C/C++ Extension, CMake, C-TestMate)

    You can test via:
    ```bash
    g++ --version
    clang++ --version
    cmake --version
    ```


<br><br>

---

### Compilation via Docker Container

The idea is similar to [Linux-VSCode-Setup via Docker Container](#linux-vscode-setup-via-docker-container), but you stay on Windows, spin up a container only to compile, and tear it down immediately. Your host keeps more idle resources and you skip Dev Container IDE setup—at the cost of a less seamless debugging workflow (you *can* still debug with `-g` and symbols, just with more manual path/IDE wiring).

You can use a prebuilt image from Docker Hub when it has the tools you need, or reuse a custom image (like `cpp-dev`) once you need `cmake`/`ninja` or a specific Clang version.

> You only need Docker installed and a terminal (PowerShell or Bash or use the shell inside Docker Desktop).

**GCC (few files)**

```bash
docker run --rm -it -v "${PWD}:/workdir" -w /workdir gcc:13.2 \
  g++ -std=c++23 -g -Wall -Wextra -Wpedantic myFile.cpp -o myFile.x

```

Run it inside the container:

```bash
docker run --rm -it -v "${PWD}:/workdir" -w /workdir gcc:13.2 ./myFile.x

```

Or if you have multiple files:

```bash
docker run --rm -it -v "${PWD}:/workdir" -w /workdir gcc:13.2 \
  g++ -std=c++23 -g -Wall -Wextra -Wpedantic \
  -Iinclude src/main.cpp src/lib/math.cpp -o app.x
```


**Clang (few files)**

```bash
docker run --rm -it -v "${PWD}:/workdir" -w /workdir silkeh/clang:latest \
  clang++ -std=c++23 -g -Wall -Wextra -Wpedantic myFile.cpp -o myFile.clang.x
```

Or if you have multiple files:

```bash
docker run --rm -it -v "${PWD}:/workdir" -w /workdir silkeh/clang:latest \
  clang++ -std=c++23 -g -Wall -Wextra -Wpedantic \
  -Iinclude src/main.cpp src/lib/math.cpp -o app.clang.x
```

Or use a custom image but it's very easy. Just follow the first 2 steps in [Linux-VSCode-Setup via Docker Container](#linux-vscode-setup-via-docker-container). The image name is `cpp-dev`, feel free to change it.

```bash
# Using your custom image from above (which includes clang++)
docker run --rm -it -v "${PWD}:/workdir" -w /workdir cpp-dev \
  clang++ -std=c++23 -g -Wall -Wextra -Wpedantic myFile.cpp -o myFile.clang.x

```

**CMake + Ninja (larger projects)**

Here we have to use a custom image but it's very easy. Just follow the first 2 steps in [Linux-VSCode-Setup via Docker Container](#linux-vscode-setup-via-docker-container). The image name is `cpp-dev`, feel free to change it.

```bash
docker run --rm -it -v "${PWD}:/workdir" -w /workdir cpp-dev \
  bash -c "cmake -S . -B build/docker -G Ninja -DCMAKE_BUILD_TYPE=Release && cmake --build build/docker --parallel"

```

**Cross-compiling a Windows `.exe` (best-effort)** \*not recommended

For simple projects, you can try MinGW-w64 cross-compilation in a Linux container (e.g., installing `g++-mingw-w64-x86-64` in a custom image):

```bash
x86_64-w64-mingw32-g++ -std=c++23 -O2 -static myFile.cpp -o myFile.exe

```

For real Windows releases or heavy C++ dependencies, prefer a native Windows toolchain (MSVC or MSYS2 UCRT64) over Docker cross-compilation.


<br>



<br><br>

---

### Installation via Visual Studio (Windows)

<br>

For native Windows debugging, profiling, and MSVC builds, **Visual Studio** is a strong choice. Using a **CMake Project** keeps your source tree portable and avoids `.vcxproj`-only folder quirks.


<br><br>


**Installation**

1. Install [Git for Windows](https://git-scm.com/install/windows) (or `winget install Git.Git`).
2. Download [Visual Studio](https://visualstudio.microsoft.com/downloads/) (Community is free for eligible use).
3. In the Visual Studio Installer, select **Desktop development with C++** (includes MSVC, Windows SDK, CMake, and Ninja). Optionally add **Game development with C++** if needed.


<br><br>


**Create a CMake Project**

1. Choose **CMake Project** as the template.
2. Keep the repository root separate from build output folders (use `CMakePresets.json` / `out/build/...` rather than committing generated binaries).

Example layout:

```text
Emerging-Light-Engine/
├── README.md
├── CMakeLists.txt
├── CMakePresets.json
├── cmake/
│   └── FetchLibraries.cmake
├── include/
│   └── engine.hpp
└── src/
    ├── main.cpp
    └── engine.cpp

```


<br><br>


**Root `CMakeLists.txt` (MSVC Hot Reload & Subtargets)**

```cmake
cmake_minimum_required(VERSION 3.26)
project(Emerging-Light-Engine LANGUAGES CXX)

if(POLICY CMP0141)
  cmake_policy(SET CMP0141 NEW)
  set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT
    "$<IF:$<AND:$<C_COMPILER_ID:MSVC>,$<CXX_COMPILER_ID:MSVC>>,$<$<CONFIG:Debug,RelWithDebInfo>:EditAndContinue>,$<$<CONFIG:Debug,RelWithDebInfo>:ProgramDatabase>>")
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(engine STATIC src/engine.cpp)
target_include_directories(engine PUBLIC include)

add_executable(Emerging-Light-Engine src/main.cpp)
target_link_libraries(Emerging-Light-Engine PRIVATE engine)

```


<br><br>


**External Dependencies (`FetchContent`)**

Create `cmake/FetchLibraries.cmake` and include it from `CMakeLists.txt` when you want reproducible third-party builds:

```cmake
include(FetchContent)

FetchContent_Declare(
  SDL3
  GIT_REPOSITORY [https://github.com/libsdl-org/SDL.git](https://github.com/libsdl-org/SDL.git)
  GIT_TAG release-3.2.28
)

set(SDL_SHARED OFF CACHE BOOL "" FORCE)
set(SDL_STATIC ON CACHE BOOL "" FORCE)
set(SDL_TEST OFF CACHE BOOL "" FORCE)

FetchContent_MakeAvailable(SDL3)

```

Then link it in your target:

```cmake
target_link_libraries(Emerging-Light-Engine PRIVATE SDL3::SDL3-static)

```


<br><br>


**CLI Build with `CMakePresets.json`**

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "msvc-ninja-debug",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/out/build/msvc-ninja-debug",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug"
      }
    }
  ],
  "buildPresets": [
    {
      "name": "msvc-ninja-debug",
      "configurePreset": "msvc-ninja-debug"
    }
  ]
}
```

Run from a **Developer PowerShell for VS** prompt:

```powershell
cmake --preset msvc-ninja-debug
cmake --build --preset msvc-ninja-debug --parallel
```






<br><br>

---

# LINUX

<br>

---

<br><br>

---

### Overview of C++ Setup Options [Linux]

<br>


C++ development on Linux is generally straightforward because most distributions ship mature toolchains, debuggers, and build systems natively. In practice, you pick two layers: a **compiler** (which turns C++ into machine code) and a **build system / workflow** (which orchestrates flags, dependencies, and incremental builds). On Debian/Ubuntu-based distros, most of these are available via `apt`.

**Build System:**

| Option | Role | Best For | Trade-offs |
| --- | --- | --- | --- |
| **CMake** (with Make or Ninja) | Meta-build system | Medium/large projects, multi-IDE workflows, cross-platform builds | Steeper learning curve; extra `CMakeLists.txt` boilerplate |
| **Make** (without CMake) | Task/build runner | Small Linux-only projects, custom scripts | Manual dependency/platform handling gets tedious as projects grow |
| CMAKE with **Ninja** | Low-level build generator target | Fast incremental builds (usually generated by CMake) | Rarely hand-written directly |
| **Direct compiler invocation** (`g++`, `clang++`) | Compiler driver | Quick snippets, single-file tests, learning flags | Doesn't scale for multi-target projects |

<br><br>

**Compiler Options:**

| **GCC** (`gcc` / `g++`) | GNU C++ compiler | Default Linux toolchain, broad target support | Diagnostics are good, though some teams prefer Clang tooling |
| **Clang** (`clang` / `clang++`) | LLVM C++ compiler | Fast diagnostics, sanitizers, `clangd` / `clang-tidy` ecosystem | On Linux, defaults to libstdc++ unless you pass libc++ |

<br>

> **Note on CMake:** If you choose CMake (recommended for scalability and IDE integration), spend a little time on modern target-based CMake (`target_compile_features`, `target_link_libraries`, `target_include_directories`) rather than legacy global variables.



<br><br>

---

### CMake with GCC or Clang (Recommended)

<br>

**Installation**

```bash
sudo apt update
sudo apt install -y build-essential cmake ninja-build gdb pkg-config clang clangd clang-format lldb ccache
```


**Minimal Example**

```bash
mkdir -p ~/src/cpp_demo/src && cd ~/src/cpp_demo

cat << 'EOF' > src/main.cpp
#include <iostream>
int main() { std::cout << "Hello C++!" << std::endl; }
EOF

cat << 'EOF' > CMakeLists.txt
cmake_minimum_required(VERSION 3.25)
project(cpp_demo LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 23)
add_executable(app src/main.cpp)
EOF

cmake -S . -B build -G Ninja
cmake --build build && ./build/app
```


To test a specific compiler in a separate build directory (avoiding stale cache conflicts):

```bash
cmake -S . -B build-clang -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
cmake --build build-clang

```


<br><br>

---

### GNU Compiler Collection

<br>


**Install GCC + CMAKE + Make + Ninja**

```bash
sudo apt update
sudo apt install build-essential
```


<br><br>

**Verify Version**

```bash
gcc --version
g++ --version
which gcc
```

<br><br>

**Install a specific GCC/G++ version**

Find available versions:
```bash
apt search gcc-
```

<br><br>

Install specific version:
```bash
sudo apt install gcc-11 g++-11
```

> You can install multiple version at one time.

<br><br>

**See all installed versions**

```bash
ls /usr/bin/gcc*
```

Or

```bash
update-alternatives --list gcc
```

Or

```bash
dpkg -l | grep gcc
```

<br><br>

**Switch between versions**

Systemwide:

```bash
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-10 100
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 110

sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-10 100
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 110
```

Or

```bash
sudo update-alternatives --config gcc
sudo update-alternatives --config g++
```

This opens a menu where you choose your wanted version. It should look like that:
```
Selection    Path              Priority
0            /usr/bin/gcc-11    110
1            /usr/bin/gcc-10    100
```

<br><br>

Local switching:

(directly during compiling)
```bash
g++-11 main.cpp -o program
g++-10 main.cpp -o program
```

<br><br>

(temporary)
```bash
export CC=gcc-11
export CXX=g++-11
```


<br><br>

**Removing Versions**


See all installed/registered versions:
```bash
update-alternatives --display gcc
update-alternatives --display g++
```

<br><br>

Remove specific version
```bash
sudo update-alternatives --remove gcc /usr/bin/gcc-10
sudo update-alternatives --remove g++ /usr/bin/g++-10
```

<br><br>

Remove all
```bash
sudo update-alternatives --remove-all gcc
sudo update-alternatives --remove-all g++
```


<br><br>

**Usage**

```bash
# Single file with warnings, debug info, and C++20
g++ -std=c++20 -O2 -Wall -Wextra -Wpedantic -g src/main.cpp -o app

# Multi-file compile and link
g++ -std=c++20 -O2 -Wall -Wextra -c src/math.cpp -o build/math.o
g++ -std=c++20 -O2 -Wall -Wextra -c src/main.cpp -o build/main.o
g++ build/math.o build/main.o -o build/app

# Address & Undefined Behavior sanitizers (great during development)
g++ -std=c++20 -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer src/main.cpp -o app_san

```


<br><br>

---

### Clang

<br>


**Installation**

From your distro repository (fastest, matches system packages):

```bash
sudo apt update
sudo apt install -y clang clang++ lldb lld clangd clang-format clang-tidy

```

Optional — newer LLVM/Clang releases via the official LLVM apt script (`apt.llvm.org`):

```bash
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh <version> all   # e.g., sudo ./llvm.sh 21 all

```

<br><br>

**Verify Version**

```bash
clang --version
clang++ --version
which clang++

```

<br><br>

**Install & Switch Between Versions**

Install multiple major versions if your repo provides them:

```bash
sudo apt install -y clang-18 clang++-18 clang-19 clang++-19
ls /usr/bin/clang++*

```

System-wide via `update-alternatives`:

```bash
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-18 180
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-19 190

sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-18 180
sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-19 190

sudo update-alternatives --config clang
sudo update-alternatives --config clang++

```

Local switching:

```bash
clang++-19 -std=c++20 main.cpp -o program
CC=clang-19 CXX=clang++-19 cmake -S . -B build -G Ninja

```

<br><br>

**Removing Versions**

```bash
sudo update-alternatives --remove clang /usr/bin/clang-18
sudo update-alternatives --remove clang++ /usr/bin/clang++-18
sudo apt remove -y clang-18 clang++-18

```

<br><br>

**Usage**

```bash
# Compile with warnings and lld linker
clang++ -std=c++20 -O2 -Wall -Wextra -Wpedantic -fuse-ld=lld src/main.cpp -o app

# Sanitizers
clang++ -std=c++20 -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer src/main.cpp -o app_san

# Optional: use LLVM's libc++ instead of GCC's libstdc++ (requires libc++-dev / libc++abi-dev)
clang++ -std=c++20 -stdlib=libc++ src/main.cpp -o app_libcxx
```



<br><br>

---

### CMake in (a bit) more detail

<br>

**Installation & Verify**

```bash
sudo apt update
sudo apt install -y cmake pkg-config
cmake --version
```

<br><br>


**Small Project (Single Executable)**

```bash
mkdir -p ~/src/cpp_small/src && cd ~/src/cpp_small

cat << 'EOF' > src/main.cpp
#include <iostream>
int main() { std::cout << "Hello CMake!" << '\n'; }
EOF

cat << 'EOF' > CMakeLists.txt
cmake_minimum_required(VERSION 3.25)
project(cpp_small LANGUAGES CXX)

add_executable(app src/main.cpp)
target_compile_features(app PRIVATE cxx_std_23)
target_compile_options(app PRIVATE -Wall -Wextra -Wpedantic)
EOF

cmake -S . -B build
cmake --build build -j
./build/app
```


<br><br>


**Large Project Layout (Libraries, Headers, Tests, Presets)**

```text
project_root/
├── CMakeLists.txt
├── CMakePresets.json
├── cmake/
│   └── CompilerWarnings.cmake
├── include/mylib/
│   └── math.hpp
├── src/
│   ├── main.cpp
│   └── lib/
│       ├── CMakeLists.txt
│       └── math.cpp
└── tests/
    └── CMakeLists.txt
```


<br><br>


**Modular `CMakeLists.txt` & Subdirectories**

```cmake
cmake_minimum_required(VERSION 3.25)
project(big_app VERSION 0.1.0 LANGUAGES CXX)

option(BUILD_TESTING "Build tests" ON)
option(ENABLE_SANITIZERS "Enable ASan/UBSan in debug builds" OFF)

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
include(CompilerWarnings)

add_subdirectory(src/lib)

add_executable(big_app src/main.cpp)
target_link_libraries(big_app PRIVATE mylib::math)
set_project_warnings(big_app)

if(ENABLE_SANITIZERS)
  target_compile_options(big_app PRIVATE -fsanitize=address,undefined -fno-omit-frame-pointer)
  target_link_options(big_app PRIVATE -fsanitize=address,undefined)
endif()

if(BUILD_TESTING)
  enable_testing()
  add_subdirectory(tests)
endif()
```

`src/lib/CMakeLists.txt`:

```cmake
add_library(math STATIC math.cpp)
add_library(mylib::math ALIAS math)

target_include_directories(math
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/../../include>
    $<INSTALL_INTERFACE:include>
)
target_compile_features(math PUBLIC cxx_std_20)
```


<br><br>


**External Dependencies (`find_package` & `FetchContent`)**

```cmake
find_package(fmt CONFIG QUIET)
if(fmt_FOUND)
  target_link_libraries(big_app PRIVATE fmt::fmt)
else()
  include(FetchContent)
  FetchContent_Declare(
    fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG 11.0.2
  )
  FetchContent_MakeAvailable(fmt)
  target_link_libraries(big_app PRIVATE fmt::fmt)
endif()
```


<br><br>


**Build Types, Presets & Install**

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "debug",
      "binaryDir": "${sourceDir}/build/debug",
      "cacheVariables": { "CMAKE_BUILD_TYPE": "Debug" }
    },
    {
      "name": "release",
      "binaryDir": "${sourceDir}/build/release",
      "cacheVariables": { "CMAKE_BUILD_TYPE": "Release" }
    }
  ]
}

```

```bash
cmake --preset release
cmake --build --preset release --parallel
cmake --install build/release --prefix /usr/local
ctest --test-dir build/debug --output-on-failure

```


<br><br>


**Exporting `compile_commands.json` (IDEs / `clangd`)**

```bash
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
ln -sf build/compile_commands.json compile_commands.json

```





<br><br>

---

### CMake with Ninja

<br>

**Installation & Verify**

```bash
sudo apt update
sudo apt install -y cmake ninja-build ccache
ninja --version

```


<br><br>


**Small Project Configure & Build**

```bash
cmake -S . -B build-ninja -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-ninja
./build-ninja/app

```


<br><br>


**Large Project Workflows (Parallelism, Targets, Re-Configure)**

```bash
# Separate build trees per configuration/compiler (no cache clobbering)
cmake -S . -B build/gcc-debug -G Ninja -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_BUILD_TYPE=Debug
cmake -S . -B build/clang-rel -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_BUILD_TYPE=Release

# Build a single target inside a large project
ninja -C build/clang-rel math

# Limit jobs (e.g., to avoid OOM during heavy template/LTO builds)
ninja -C build/clang-rel -j 4

# Inspect Ninja targets and explain why a rebuild happens
ninja -C build/clang-rel -t targets all
ninja -C build/clang-rel -d explain

```


<br><br>


**Combining Ninja with `ccache` & `CMAKE_EXPORT_COMPILE_COMMANDS`**

```bash
cmake -S . -B build/ninja-cache -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DCMAKE_CXX_COMPILER_LAUNCHER=ccache \
  -DCMAKE_EXPORT_COMPILE_COMMANDS=ON

cmake --build build/ninja-cache
ccache -s

```


<br><br>


**CMake Presets with Ninja**

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "ninja-dev",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/ninja-dev",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON",
        "CMAKE_CXX_COMPILER_LAUNCHER": "ccache"
      }
    }
  ],
  "buildPresets": [
    {
      "name": "ninja-dev",
      "configurePreset": "ninja-dev",
      "jobs": 8
    }
  ]
}

```

```bash
cmake --preset ninja-dev
cmake --build --preset ninja-dev

```




<br><br>

---

### Make (without CMake)

<br>


**Installation & Verify**

```bash
sudo apt update
sudo apt install -y build-essential
make --version
```

<br><br>



**Small Project `Makefile` (Single/Few Files)**

```makefile
CXX      := g++
CXXFLAGS := -std=c++23 -O2 -Wall -Wextra -Wpedantic -MMD -MP
TARGET   := app
SRCS     := src/main.cpp
OBJS     := $(SRCS:src/%.cpp=build/%.o)
DEPS     := $(OBJS:.o=.d)

.PHONY: all clean run
all: $(TARGET)

$(TARGET): $(OBJS)
	$(CXX) $^ -o $@

build/%.o: src/%.cpp
	@mkdir -p $(dir $@)
	$(CXX) $(CXXFLAGS) -c $< -o $@

run: $(TARGET)
	./$(TARGET)

clean:
	rm -rf build $(TARGET)

-include $(DEPS)
```


<br><br>


**Large Project `Makefile` (Recursive/Multi-Dir, Static Lib, Sanitizers, `pkg-config`)**

```makefile
CXX        := g++
AR         := ar
CXXFLAGS   := -std=c++20 -O2 -Wall -Wextra -Wpedantic -Iinclude -MMD -MP
LDFLAGS    :=
LDLIBS     :=

SRC_DIRS   := src/lib src/app
BUILD_DIR  := build

LIB_SRCS   := $(wildcard src/lib/*.cpp)
LIB_OBJS   := $(LIB_SRCS:src/lib/%.cpp=$(BUILD_DIR)/lib/%.o)
STATIC_LIB := $(BUILD_DIR)/libmycore.a

APP_SRCS   := $(wildcard src/app/*.cpp)
APP_OBJS   := $(APP_SRCS:src/app/%.cpp=$(BUILD_DIR)/app/%.o)
TARGET     := $(BUILD_DIR)/app

# Optional pkg-config dependency example (e.g., openssl, sqlite3)
PKGS       ?=
ifneq ($(strip $(PKGS)),)
  CXXFLAGS += $(shell pkg-config --cflags $(PKGS))
  LDLIBS   += $(shell pkg-config --libs $(PKGS))
endif

.PHONY: all debug release asan clean distclean

all: $(TARGET)

debug: CXXFLAGS := -std=c++20 -O0 -g3 -Wall -Wextra -Wpedantic -Iinclude -MMD -MP
debug: $(TARGET)

release: CXXFLAGS := -std=c++20 -O3 -DNDEBUG -flto -Wall -Wextra -Wpedantic -Iinclude -MMD -MP
release: LDFLAGS  += -flto
release: $(TARGET)

asan: CXXFLAGS := -std=c++20 -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer -Iinclude -MMD -MP
asan: LDFLAGS  += -fsanitize=address,undefined
asan: $(TARGET)

$(STATIC_LIB): $(LIB_OBJS)
	@mkdir -p $(dir $@)
	$(AR) rcs $@ $^

$(TARGET): $(APP_OBJS) $(STATIC_LIB)
	@mkdir -p $(dir $@)
	$(CXX) $(LDFLAGS) $^ $(LDLIBS) -o $@

$(BUILD_DIR)/lib/%.o: src/lib/%.cpp
	@mkdir -p $(dir $@)
	$(CXX) $(CXXFLAGS) -c $< -o $@

$(BUILD_DIR)/app/%.o: src/app/%.cpp
	@mkdir -p $(dir $@)
	$(CXX) $(CXXFLAGS) -c $< -o $@

clean:
	rm -rf $(BUILD_DIR)

distclean: clean

-include $(LIB_OBJS:.o=.d) $(APP_OBJS:.o=.d)
```


<br><br>


**Usage Examples**

```bash
# Standard build
make -j$(nproc)

# Switch compiler or build profile
make CXX=clang++ -j$(nproc)
make asan -j$(nproc)
make release PKGS="sqlite3" -j$(nproc)

# Clean build artifacts
make clean
```




















































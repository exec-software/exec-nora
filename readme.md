# Nora

Nora is a CMake toolkit for C++ workspaces that contain several libraries
and applications. Each project declares its source directories and names its
dependencies. Nora discovers files, resolves transitive dependencies and
creates the CMake targets for the workspace.

Use the same project definitions in CLion, a terminal or CI. When you add a
source file, reload the CMake project to include it in the next build.

[Function reference](docs/reference.md) · [Contributing](CONTRIBUTING.md) ·
[Security](SECURITY.md) ·
[Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)

## Build a workspace

This example uses Bash, Git, CMake 3.13 or later for the `-S` and `-B`
options, and a C++17 compiler. The default flags target x86-64. CI builds
with GCC on Linux.

Create a workspace with Nora in a subdirectory named `nora`. The install
script creates a `.nora` marker and local output directories.

```sh
mkdir my-workspace
cd my-workspace
git clone https://github.com/exec-software/exec-nora.git nora
./nora/scripts/install.sh
mkdir -p hello/src
```

Create `CMakeLists.txt` at the workspace root. Nora looks for a
`CMakeLists.txt` in each immediate project directory. Call `nora_finalize()`
once, after loading those projects.

```cmake
cmake_minimum_required(VERSION 3.7)
project(Workspace LANGUAGES C CXX)
include(nora/nora.cmake)
nora_directory_add_all()
nora_finalize()
```

In `hello/CMakeLists.txt`, declare an executable named `Hello`.

```cmake
nora_project_create(Hello)
nora_global_project_description("Workspace greeting")
nora_project_files_source_add_all(src)
nora_project_install(EXEC)
```

Add the entry point in `hello/src/main.cpp`.

```cpp
#include <cstdio>

int main() {
    std::puts("Hello from Nora");
}
```

From the workspace root, configure, build and run the executable.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug64
cmake --build build
./.pipeline/Debug64/Hello
```

The program prints `Hello from Nora`. Open `hello/Hello.config.md` to see
the source files, include paths, definitions and libraries Nora resolved.

## Add libraries and dependencies

Choose `STATIC` or `DYNAMIC` in `nora_project_install` to build a library.
Use `VIRTUAL` for an interface target that groups dependencies without a
compiled output. To link a project called `MathLib`, add the following to the
consumer's project definition before its install call.

```cmake
nora_project_dependency_add(MathLib)
```

Nora passes the package's include directories and definitions through the
dependency graph. For shared libraries, mark public declarations with the
generated export macro, such as `NORA_EXPORT_MATHLIB`. The
[project reference](docs/reference.md#projects) also covers test targets,
output names and per-project settings.

## Build configurations

| Build type | Compiler settings | Typical use |
| --- | --- | --- |
| `Debug64` | `-O0 -g` | Step through application code |
| `Release64` | `-O3 -s` | Build an optimized, stripped binary |
| `Profile64` | `-O3 -g` | Profile optimized code with symbols |
| `Verify64` | `-O0 -g` and AddressSanitizer | Detect memory errors |

Use a separate build directory for each configuration. Executables and
libraries go to `.pipeline/<build-type>/` by default. The
[compiler flags](cxx/nora.cxx.flags.cmake) include x86-specific instructions
and suppress several warnings. Review them before adopting a different
architecture or warning policy.

## Package lookup

Nora searches up to 24 levels above a project for a shared `code/vendor`
directory and can write package metadata outside the workspace. Without a
shared directory, it uses `.packages/` inside the CMake build directory.
Only use trusted package directories. Their `.pck` files influence header
search paths and the libraries linked into your application.

See the [function reference](docs/reference.md) for source discovery,
platform filters, package configuration and generated definitions.

## Project information

[Contributors](CONTRIBUTORS.md) ·
[Enterprise support](mailto:admin@executesoftware.com)

Execute Software distributes Nora under the [MIT License](LICENSE).

## Source package

[Package Nora with Djinn](docs/djinn.md).

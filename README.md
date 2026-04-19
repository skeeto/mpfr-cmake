# mpfr-cmake

A drop-in `CMakeLists.txt` for [GNU MPFR](https://www.mpfr.org/), the multiple-precision floating-point library. This repository tracks upstream MPFR unmodified and adds a single top-level `CMakeLists.txt` that builds `libmpfr` with CMake instead of autotools.

The purpose is to make MPFR usable from CMake-based projects via `FetchContent`, without the complications of wrapping autotools in `ExternalProject_Add`.

MPFR depends on GMP. The build picks up an existing `GMP::gmp` target (e.g. from a sibling `FetchContent` of [gmp-cmake](https://github.com/skeeto/gmp-cmake)), falls back to `find_package(GMP CONFIG)`, and finally to `find_library(gmp)` against a system-installed GMP.

## Usage

Add to your project's `CMakeLists.txt`:

```cmake
include(FetchContent)
FetchContent_Declare(
  gmp
  GIT_REPOSITORY https://github.com/skeeto/gmp-cmake.git
  GIT_TAG        v6.3.0
)
FetchContent_Declare(
  mpfr
  GIT_REPOSITORY https://github.com/skeeto/mpfr-cmake.git
  GIT_TAG        v4.2.2
)
FetchContent_MakeAvailable(gmp mpfr)

add_executable(my_app main.c)
target_link_libraries(my_app PRIVATE MPFR::mpfr)
```

`MPFR::mpfr` transitively pulls in `GMP::gmp`, so there's no need to link it explicitly.

If a system GMP is acceptable, the `gmp` `FetchContent_Declare` can be omitted — MPFR will fall back to `find_library(gmp)`.

Tag names track upstream MPFR versions (`v4.2.2`, etc.).

## Targets

- `MPFR::mpfr` — the C library (`libmpfr`); transitively links `GMP::gmp`

## Standalone build and `find_package`

```
cmake -B build
cmake --build build
cmake --install build --prefix /usr/local
```

Downstream projects can then use:

```cmake
find_package(MPFR 4.2 REQUIRED)
target_link_libraries(my_app PRIVATE MPFR::mpfr)
```

`MPFRConfig.cmake` re-resolves GMP at consumer configure-time using the same `find_package` → `find_library` fallback, so `GMP::gmp` is available transitively without the consumer doing anything.

Options:

- `-DBUILD_SHARED_LIBS=ON` — build a shared library instead of static (default off)

## Scope

A single-file CMake replacement can't match everything the autotools build does. What's included:

- `libmpfr`
- All generic-C sources
- 32-bit and 64-bit hosts
- Static and shared builds
- Thread-local storage via C11 `_Thread_local`
- `find_package(MPFR)` support via an installed `MPFRConfig.cmake`

What's not:

- Cross-compilation
- The autotools test suite (`make check`)
- `mpfr.pc` pkg-config file
- mini-gmp mode (`--with-mini-gmp`)
- Decimal-float support (`--enable-decimal-float`)
- `_Float128` support (`--enable-float128`)
- Logging (`--enable-logging`)
- Shared cache with pthread / C11-threads locking (`--enable-shared-cache`)
- Tools under `tools/` and `tune/`, examples under `examples/`

MPFR has no hand-tuned assembly upstream, so unlike the GMP port there is no performance gap to document — the generic-C build is the only build.

## License

MPFR is distributed under the GNU LGPL v3. See `COPYING.LESSER` in this repository. The `CMakeLists.txt` inherits those terms.

# Building and Testing

## Build

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

Standalone — no dependency on teez-cli.

## Optional embedded worker tests

When `teez-worker` is a sibling directory, CMake adds `teez_worker_lib` and enables worker integration tests without a separate binary.

## Run core's own tests via teez CLI

`teez.config.lua` in repo root:

```lua
runners = {
    ctest = { build_dir = "build", regex = "^unit_" },
}
```

```bash
../teez-cli/build/teez run .
```

## Coverage

```bash
cmake -B build -DTEEZ_ENABLE_COVERAGE=ON
cmake --build build
ctest --test-dir build
cmake --build build --target coverage
```

## Fuzz targets

```bash
cmake -B build -DTEEZ_ENABLE_FUZZ=ON
cmake --build build --target fuzz_core
```

Corpus: `fuzz/corpus/`.

## Code quality

CI runs clang-format, clang-tidy, matrix builds. See `.github/workflows/ci.yml`.

## TDD expectation

New behavior → Catch2 test in `tests/` first, then implementation.

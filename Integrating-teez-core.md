# Integrating teez-core

## CMake consumer

```cmake
add_subdirectory(path/to/teez-core)
target_link_libraries(my_tool PRIVATE teez_core)
```

Or use `TeezResolveCore.cmake` from teez-cli/worker repos.

## Required compile definitions

When embedding discovery/run:

```cpp
#include "teez/core/discovery.hpp"
#include "teez/core/install_paths.hpp"
#include "teez/core/runner.hpp"

const auto plugins = teez::core::resolve_bundled_plugins_dir();
const auto discovery = teez::core::make_discovery_context(config, plugins);
```

Ship `teez-core/plugins` next to your binary at `share/teez/plugins` or set `TEEZ_PLUGIN_DIR` env.

## Minimal run loop

```cpp
teez::core::RunContext ctx{ .command = "run", .target_path = path };
teez::core::run_context(discovery, ctx, [](const nlohmann::json& event) {
    std::cout << event.dump() << '\n';
});
```

## Plugin dir at install time

`resolve_bundled_plugins_dir()` checks:

1. `TEEZ_PLUGIN_DIR` env (must contain `*.json` manifests)
2. `<executable>/../share/teez/plugins`
3. Compile-time `TEEZ_PLUGIN_DIR` fallback

## Do not embed teez-cli

For custom hosts, link **teez-core** only. CLI adds argument parsing and Tuinator UI.

## Versioning

teez-core, teez-cli, and teez-worker are separate git repos. Pin compatible commits or tags in your superproject.

# Writing Plugins

## 1. Create manifest

`plugins/my-runner.json`:

```json
{
  "name": "my-runner",
  "plugin": "my-runner.lua",
  "anchors": ["my-tool.toml"],
  "priority": 110
}
```

## 2. Implement Lua plugin

`plugins/my-runner.lua`:

```lua
function list(context)
    local output = sys.exec("my-tool", { "list", context.target_path })
    local tests = {}
    for line in output:gmatch("[^\r\n]+") do
        if line ~= "" then table.insert(tests, line) end
    end
    return tests
end

function build_command(context)
    return {
        command = "my-tool",
        args = { "run", context.target_path },
    }
end

function parse_line(line)
    if line:match("^PASS ") then
        return { event = "pass", id = line:sub(6) }
    end
    if line:match("^FAIL ") then
        return { event = "fail", id = line:sub(6), message = line }
    end
    return { event = "output", text = line }
end
```

## 3. Configure project

```lua
return {
    plugins_dir = "plugins",
    plugins = { "my-runner" },
    runners = {
        my_runner = {
            args = { "--verbose" },
        },
    },
}
```

## 4. Test discovery

```bash
teez discover .
teez list .
teez run . --simple
```

## Optional: `build_list_command`

Some plugins separate list vs run commands (see ctest plugin). Override when `list` needs different args than `build_command`.

## Coverage integration

Plugins can implement `build_coverage_run` for `--with-coverage` support (see pytest plugin in `teez-core/plugins/`).

## Testing plugins

Add C++ integration tests under `teez-core/tests/` that point `DiscoveryContext` at a temp plugins directory with your manifest (see `test_discovery.cpp`).

## Reference plugins

| Plugin | Good for learning |
|--------|-------------------|
| `dummy.lua` | Minimal echo example |
| `teez-plugin-pytest.lua` | External tool + line parsing |
| `teez-plugin-ctest.lua` | Complex list/build |
| `teez-plugin-worker.lua` | Delegates to worker binary/subcommand |

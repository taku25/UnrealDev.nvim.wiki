# Configuration

`UnrealDev.nvim` leverages the configuration system provided by **[[UNL.nvim](https://www.google.com/search?q=UNL.nvim)](https://www.google.com/search?q=UNL.nvim)**.

Configuration can be set globally in your Neovim config file, or on a per-project basis using an `.unlrc` file placed in the root of your Unreal Engine project.

### Global Configuration (in `init.lua`)

You can pass options to the `setup()` function of each individual plugin within the `config` block of `lazy.nvim`, or wherever you manage your plugin setups.

```lua
-- Example: Configuring UEP.nvim and USH.nvim
config = function()
    require('uep').setup {
        -- Manually specify the engine path if auto-detection fails
        engine_path = "C:/Program Files/Epic Games/UE_5.4",
        
        -- Other UEP options...
    }
    
    require('ubt').setup {
        -- Manually specify the engine path
        engine_path = "C:/Program Files/Epic Games/UE_5.4",
        
        -- Other USH options...
    }
    
    -- Configuration for other plugins...
    require('ubt').setup { ... }
    require('ulg').setup { ... }
end
```

### Project-Specific Configuration (.ubtrc.json, .unlrc.json)

For settings that need to change per-project, you can create an `rc` file in your project's root directory (where the `.uproject` file is located) named after the plugin (e.g., `.ubtrc`). Alternatively, if you want to use a common configuration file for all plugins, you can use a filename like `.unlrc` and specify that filename in each plugin's configuration file to use the common settings file.

```lua
opts = {
  project = {
    localrc_filename = ".ubtrc",
  }
}
```

This is the recommended way to manage paths and project-specific behaviors. Settings in this file will override global settings.

```json
{
  "engine_path": "D:/CustomEngineBuilds/UE_5.4_Source",
  "logging": {
    "level": "info",
    "echo": { "level": "warn" },
    "notify": { "level":  "error", "prefix":  "[UDEV]" },
    "file": { "enable": true, "max_kb":  512, "rotate": 3, "filename": "udev.log" },
    "perf": { "enabled": false, "patterns": { "^refresh" }, "level":  "trace" },
  },
}
```
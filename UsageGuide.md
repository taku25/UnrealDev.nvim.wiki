# Usage Guide

This guide introduces the recommended workflow for Unreal Engine development using the UnrealDev.nvim suite.

## 🚀 Workflow Overview

1.  **Index**: Analyze project structure (`:UEP refresh`).
2.  **Navigation**: Move via logical tree, search, and definition jumps.
3.  **Coding**: Open includes, switch header/source, create classes.
4.  **Asset Tracking**: Check Blueprint references (`UEA`).
5.  **Debug**: Start debugging immediately with zero config (`:UDB run_debug`).
6.  **Smart Build**: Automatically switch between "Build" and "Live Coding" based on the editor's status.

-----

## Step 1: Project Indexing (Foundation)

First, navigate to the root of your Unreal Engine project and run the following command:

```vim
:UEP refresh
```

This is the **most important command**. It scans the entire project, analyzes module structures, and builds an intelligent cache.
This cache forms the foundation for file searching, tree views, and the automatic generation of debug configurations.

## Step 2: Code Navigation (Navigation)

Once the cache is built, you can navigate your project using your preferred style.

### A. Dedicated Side Panel (:UNX toggle)

Using `UNX.nvim`, you can view your project in a logical structure dedicated to Unreal Engine (Game, Plugins, Engine).

```vim
:UNX toggle
```

### B. Neo-tree Integration

If you prefer `neo-tree.nvim`, you can continue to use it with the `neo-tree-unl` source.

```vim
:UEP tree
```

### C. High-Speed File Search (:UEP files)

If you know the file name, the picker is the fastest way to get there.

```vim
:UEP files
```

### 💡 Pro Tip: Advanced Navigation

Setting up the following keymaps allows instant navigation to the file or definition under your cursor.

```lua
-- Open the include file under the cursor (Enhances standard 'gf')
vim.keymap.set('n', '<leader>gf', require('UEP.api').open_file, { noremap = true, silent = true })

-- Jump to actual definition, even for Forward Declarations
vim.keymap.set('n', 'gd', require('UEP.api').goto_definition, { noremap = true, silent = true })
```

## Step 3: Coding Assistance (Coding)

### Switching Header ⇔ Source

In C++ development, switching between `.h` and `.cpp` files is frequent. It is highly recommended to set this to a single key press using the API.

```lua
-- Toggle between Header and Source files (<leader>a : Alternate)
vim.keymap.set("n", "<leader>a", function()
  require("UnrealDev.api").switch_file()
end, { noremap = true, silent = true })
```

### Creating and Managing Classes

C++ class creation is handled by `UCM.nvim`.

```vim
:UCM new
```

Simply select the "Parent Class", "Class Name", and "Destination" via the wizard to generate files with boilerplate code included. You can also perform these actions using the `a` (Add) or `d` (Delete) keys within `UNX` or `neo-tree`.

## Step 4: Asset Tracking (Asset Tracking)

`UEA.nvim` allows you to track asset references without opening the Editor.

  * **CodeLens**: Displays the "Number of inheriting BPs" and "Reference count" at the top of C++ classes.
  * **Reference Jump**: Executing the CodeLens command lists the specific asset paths using that class.

## Step 5: Debug & Run (Debug & Run)

With `UDB.nvim`, no `launch.json` configuration is required.

```vim
:UDB run_debug
```

This single command automatically locates the built binary, applies the appropriate arguments, and launches `nvim-dap`.

  * **Change Target**: Run `:UDB run_debug!` (with a Bang) to select between launching the "Editor" or the "Standalone Game".

## Step 6: Smart Build & Live Coding

This is the key point for maximizing development efficiency.
Normally, you need to distinguish between a "Build (`:UBT build`)" and "Live Coding (`:ULG ...`)". However, we recommend a setting that automates this decision: **"If the Editor is running, use Live Coding; otherwise, run a normal Build."**

Add the following configuration to your `init.lua` to run the optimal build process with just `Ctrl + s`.

### 💡 Recommended Config: Smart Build

```lua
-- <C-s>: Automatically branches between Live Coding (if Editor is running) and UBT Build (if stopped)
vim.keymap.set("n", "<C-s>", function()
  require("UnrealDev.api").is_process_running({
    process_name = "UnrealEditor",
    on_complete = function(is_running)
      if is_running == false then
        -- Editor is NOT running -> Execute normal Build
        print("🚀 Starting UBT Build...")
        require("UnrealDev.api").build({})
      else
        -- Editor IS running -> Trigger Live Coding
        print("🔥 Triggering Live Coding...")
        require("UnrealDev.api").remote_command("livecoding.compile")
      end
    end
  })
end, { noremap = true, silent = true })
```

With this setup, you can keep the Editor open, modify code, and press `Ctrl+s` to instantly reflect changes (Hot Reload), enabling a high-speed iteration loop.)
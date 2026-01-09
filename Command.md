# Command System

`UnrealDev.nvim` unifies all commands from the included plugins (such as `UEP`, `UBT`, `UCM`, `ULG`, etc.) under a common **`:UDEV`** prefix.

This allows users to access all features using only `:UDEV`, without needing to remember the individual prefix for each plugin.

-----

## The Two Main Rules

The `UnrealDev.nvim` command system has two simple rules.

### 1. Prefix Replacement (The Basic Rule)

**Most commands** can be executed simply by replacing the original plugin's prefix (e.g., `:UEP`, `:UBT`) with `:UDEV`.

**Examples:**

  * `:UEP refresh` ➔ `:UDEV refresh`
  * `:UEP files` ➔ `:UDEV files`
  * `:UBT build` ➔ `:UDEV build`
  * `:USH start_sesstion` ➔ `:UDEV start_sesstion`

For details on each function, please refer to the individual plugin pages in the sidebar (e.g., [UEP.nvim](UEP.nvim)...).

### 2. Renamed Commands (Exceptions)

Some commands have been **renamed** to avoid conflicts with other plugins or to provide a more descriptive name within the wrapper.

This primarily affects commands from `UCM.nvim` and `ULG.nvim`.

Here is a mapping table for the renamed commands:

| Original Command | Wrapper Command |
| :--- | :--- |
| `:UCM new` | **`:UDEV new_class`** |
| `:UCM delete` | **`:UDEV delete_class`** |
| `:UCM rename` | **`:UDEV rename_class`** |
| `:UCM move` | **`:UDEV move_class`** |
| `:ULG start` | **`:UDEV start_log`** |
| `:ULG stop` | **`:UDEV stop_log`** |
| `:UEP system_open` | **`:UDEV system_open_file`** |
| `:UEP start` | **`:UDEV start_project`** |
| `:UEP stop` | **`:UDEV stop_project`** |
| `:UEA system_open` | **`:UDEV system_open_asset`** |
| `:UNX open` | **`:UDEV explorer_open`** |
| `:UNX close` | **`:UDEV explorer_close`** |
| `:UNX toggle` | **`:UDEV explorer_toggle`** |
| `:UNX refresh` | **`:UDEV explorer_refresh`** |
-----

> **Note:**
> You can still execute the original commands from each plugin (e.g., `:UEP`, `:UBT`) directly, bypassing the `UnrealDev.nvim` wrapper.
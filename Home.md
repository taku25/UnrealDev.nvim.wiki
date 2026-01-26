# Welcome to the UnrealDev.nvim wiki!


<table>
  <tr>
   <td><div align=center><img width="100%" alt="Main Image" src="https://github.com/user-attachments/assets/7e45b964-820b-4bc4-8643-8b8f160e1306" /></div></td>
   </tr>
</table>



# Welcome to the UnrealDev.nvim Wiki!

**UnrealDev.nvim** is an integrated wrapper plugin for Neovim, designed to streamline Unreal Engine development.

It simplifies the setup and management of a suite of powerful plugins, providing a cohesive development environment within Neovim. This plugin acts as a central hub, making it easy to install and configure all the necessary tools for Unreal Engine development.

### Core Components

`UnrealDev.nvim` bundles and manages the following essential plugins:

* **[UNL.nvim](UNL.nvim)**: (Required) A core library providing shared functionalities and configuration management for all related plugins.
* **[UEP.nvim](UEP.nvim)**: Analyzes `.uproject` files for intelligent project navigation, file finding, and Grep.
* **[UEA.nvim](UEA.nvim)**: Searches which Blueprint assets are using a specific C++ class.
* **[UBT.nvim](UBT.nvim)**: Asynchronously runs Unreal Build Tool (UBT) tasks like building, generating project files, and more.
* **[UCM.nvim](UCM.nvim)**: Manages Unreal Engine class creation (Add/Delete) directly from Neovim.
* **[ULG.nvim](ULG.nvim)**: A powerful log viewer for Unreal Engine logs, build logs, and live coding status.
* **[USH.nvim](USH.nvim)**: Interact with the Unreal Engine interactive shell (`ushell`) from within Neovim.
* **[USX.nvim](USX.nvim)**: A dedicated syntax plugin providing enhanced highlighting for Unreal C++ and Shaders.
* **[UNX.nvim](UNX.nvim)**: A dedicated side-panel explorer for navigating project structure, class symbols, and performance insights.
* **[UDB.nvim](UDB.nvim)**: A debugger bridge for Unreal Engine (wraps nvim-dap).
* **[blink-cmp-unreal](blink-cmp-unreal)**: A completion source for blink-cmp, providing intelligent suggestions for Unreal Engine C++.

* **(Dependencies)**: Includes parsers like [tree-sitter-unreal-cpp](tree-sitter-unreal-cpp) and [tree-sitter-unreal-shader](tree-sitter-unreal-shader) for accurate code parsing.

### Getting Started

1.  **[Installation](Installation)**: Learn how to install `UnrealDev.nvim` and its dependencies.
2.  **[Configuration](Configuration)**: Set up the plugin and its components to fit your workflow.
3.  **[UsageGuide](UsageGuide)**: Learn how to use the plugin commands and features.
4.  **[Features](Features)**: Explore the capabilities of the bundled plugins.

**Please select your preferred language below:**

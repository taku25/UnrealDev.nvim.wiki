# Features

`UnrealDev.nvim` itself is a wrapper plugin. Its main feature is simplifying the installation and management of the entire Unreal Engine development suite for Neovim.

The actual development features are provided by the component plugins.

### Feature Highlights by Plugin

  * **[[UEP.nvim](https://www.google.com/search?q=UEP.nvim)](https://www.google.com/search?q=UEP.nvim)** (Project Management)

      * Blazing fast file search (`:UEP files`).
      * Intelligent cross-project Grep (`:UEP Grep Engine <SearchTerm>`).
      * Module-specific Grep (`:UEP GrepModule <ModuleName> <SearchTerm>`).
      * Cache management (`:UEP refresh`, `:UEP cleanup`).

  * **[[UBT.nvim](https://www.google.com/search?q=UBT.nvim)](https://www.google.com/search?q=UBT.nvim)** (Build Tool)

      * Asynchronously run build, clean, and project file generation tasks.
      * UI picker (Telescope/fzf-lua) for selecting build targets.
      * Progress feedback using `fidget.nvim`.

  * **[[UCM.nvim](https://www.google.com/search?q=UCM.nvim)](https://www.google.com/search?q=UCM.nvim)** (Class Management)

      * Add new UE classes (`.h`/`.cpp`) based on templates.
      * Delete existing classes.
      * UI for selecting parent classes (with header preview).

  * **[[ULG.nvim](https://www.google.com/search?q=ULG.nvim)](https://www.google.com/search?q=ULG.nvim)** (Log Viewer)

      * Real-time log tailing (`:ULG start`).
      * Integration with UBT to display build logs.
      * Jump from log errors directly to the source code file/line.
      * Execute remote commands (e.g., `livecoding.compile`, `stat fps`) in the editor.
      * Powerful filtering by category and regex.

  * **[[USH.nvim](https://www.google.com/search?q=USH.nvim)](https://www.google.com/search?q=USH.nvim)** (Shell)

      * Persistent, asynchronous session with the Unreal `ushell`.
      * Run commands (`.build`, `.cook`, `.run`) from Neovim.
      * Configurable output (e.g., send to https://www.google.com/search?q=ULG.nvim or `vim.notify`).

  * **[[USX.nvim](https://www.google.com/search?q=USX.nvim)](https://www.google.com/search?q=USX.nvim)** (Syntax)

      * Provides syntax highlighting files for `tree-sitter-unreal-cpp` and `tree-sitter-unreal-shader`.
      * Highlights Unreal-specific macros (e.g., `UCLASS`, `UPROPERTY`) and shader files (`.ush`, `.usf`).

  * **[[neo-tree-unl.nvim](https://www.google.com/search?q=neo-tree-unl.nvim)](https://www.google.com/search?q=neo-tree-unl.nvim)** (Explorer)

      * Provides an IDE-like solution explorer view for `neo-tree.nvim`, understanding the structure of an Unreal project.
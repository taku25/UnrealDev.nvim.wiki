# Installation

`UnrealDev.nvim` is designed to be easily installed using a modern plugin manager like [lazy.nvim](https://github.com/folke/lazy.nvim).

The main advantage of this wrapper plugin is that you only need to add `UnrealDev.nvim` and list its required components in its `dependencies`.

### Prerequisites

  * Neovim v0.11.3 or later
  * [**UNL.nvim**](https://github.com/taku25/UNL.nvim) (**Required**)
  * [**sqlite.lua**](https://github.com/kkharji/sqlite.lua) (**Required**)
  * [fd](https://github.com/sharkdp/fd) (**Required for project scanning**)
  * [rg](https://github.com/BurntSushi/ripgrep) (**Required for project Grep**)
  * **Optional (Strongly recommended for the full experience):**
      * **UI (Picker):**
          * [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)
          * [fzf-lua](https://github.com/ibhagwan/fzf-lua)
      * **UI (Tree View):**
          * [**neo-tree.nvim**](https://github.com/nvim-neo-tree/neo-tree.nvim)
          * [**neo-tree-unl.nvim**](https://github.com/taku25/neo-tree-unl.nvim) (**Required** to use `:UEP tree`, `:UEP module_tree` commands)

### Using lazy.nvim

This is a recommended setup example using `lazy.nvim`. This example includes all major components.

```lua
return {
    'taku25/UnrealDev.nvim',
    -- Trigger loading on C++ file types or with the UDEV command
    ft = { "cpp", "c" }, 
    cmd = { "UDEV" }, 
    
    dependencies = {
        -- Recommended UI plugins
        "j-hui/fidget.nvim",
        "nvim-telescope/telescope.nvim",

        -- Core UnrealDev plugins
        { 'taku25/UNL.nvim', lazy=false}, -- Required
        {
           'taku25/UEP.nvim',
            dependencies = {
              'kkharji/sqlite.lua',
            },
        }, 
        'taku25/UBT.nvim',
        'taku25/UCM.nvim',
        'taku25/USH.nvim',
        'taku25/ULG.nvim',
        'taku25/UNX.nvim',

        -- Syntax and Parsers
        { 'taku25/USX.nvim', lazy=false }, -- Syntax highlighting
        { 
          'nvim-treesitter/nvim-treesitter',
            branch = "main",
            config = function(_, opts)
              vim.api.nvim_create_autocmd('User', { pattern = 'TSUpdate',
                callback = function()
                  local parsers = require('nvim-treesitter.parsers')
                  parsers.cpp = {
                    install_info = {
                      url  = 'https://github.com/taku25/tree-sitter-unreal-cpp',
                      revision  = '67198f1b35e052c6dbd587492ad53168d18a19a8',
                    },
                  }
                  parsers.ushader = {
                    install_info = {
                      url  = 'https://github.com/taku25/tree-sitter-unreal-shader',
                      revision  = '26f0617475bb5d5accb4d55bd4cc5facbca81bbd',
                    },
                  }
              end
            })
            local langs = { "c", "cpp", "ushader","json"  }
            require("nvim-treesitter").install(langs)
            local group = vim.api.nvim_create_augroup('MyTreesitter', { clear = true })
            vim.api.nvim_create_autocmd('FileType', {
                group = group,
                pattern = langs,
                callback = function(args)
                  vim.treesitter.start(args.buf)
                  vim.bo[args.buf].indentexpr = "v:lua.require'nvim-treesitter'.indentexpr()"
                end,
            })
          end
      }
    },
    config = function()
        require("UnrealDev").setup({})
        -- Individual plugin settings can be configured here
        -- require('uep').setup { ... }
        -- require('ubt').setup { ... }
    end
}
```

neo-tree-unl sample

```lua
  { -- neo-tree main
    "nvim-neo-tree/neo-tree.nvim",
    branch = "v3.x",
    dependencies = {
      "nvim-lua/plenary.nvim",
      "MunifTanjim/nui.nvim",
      "nvim-tree/nvim-web-devicons",
      {
          'taku25/neo-tree-unl.nvim'
          dependencies = {
            'taku25/UNL.nvim'
          },
      },
    },
    cmd = {
        "Neotree",
    },
    -- lazy=false,
    opts = {
      filesystem = {
        hijack_netrw_behavior = "open_current",
      },
      open_files_do_not_replace_types = {
        "terminal",
        "Trouble",
        "qf",
        "edgy",
        "ulg-trace",
        "ulg-general-log",
        "unreal-log",
        "dap_repl",
        "dapui_console",
        "dapui_watches",
        "dapui_stacks",
        "dapui_breakpoints",
        "dapui_scopes",
      }, -- when opening files, do not use windows containing these filetypes or buftypes
      sources = {
        "filesystem",
        "buffers",
        "git_status",
        "neo-tree.sources.uproject",
        "neo-tree.sources.insights",
      },
      source_selector = {
        winbar = true,
        sources = {
          { source = "filesystem", display_name = "filesystem" },
          { source = "uproject", display_name = "uproject" },
          { source = "insights", display_name = "insights" },
        },
      },
    },
  }
```
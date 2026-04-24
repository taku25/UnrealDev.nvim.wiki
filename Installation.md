# Installation

`UnrealDev.nvim` is designed to be easily installed using a modern plugin manager like [lazy.nvim](https://github.com/folke/lazy.nvim).

The main advantage of this wrapper plugin is that you only need to add `UnrealDev.nvim` and list its required components in its `dependencies`.

### Prerequisites

  * Neovim v0.11.3 or later
  * [**UNL.nvim**](https://github.com/taku25/UNL.nvim) (**Required**)
  * [fd](https://github.com/sharkdp/fd) (**Required for project scanning**)
  * [rg](https://github.com/BurntSushi/ripgrep) (**Required for project Grep**)
  * **Optional (Strongly recommended for the full experience):**
      * **UI (Picker):**
          * [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)
          * [fzf-lua](https://github.com/ibhagwan/fzf-lua)
      * **UI (Tree View):**
          * [**neo-tree.nvim**](https://github.com/nvim-neo-tree/neo-tree.nvim)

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
        { 
            'taku25/UNL.nvim', 
            lazy=false,
            build = "cargo build --release --manifest-path scanner/Cargo.toml"
        }, -- Required
        {
           'taku25/UEP.nvim',
        }, 
        'taku25/UBT.nvim',
        'taku25/UCM.nvim',
        'taku25/USH.nvim',
        'taku25/ULG.nvim',
        {
            'taku25/UNX.nvim', -- Logical View 
            dependencies = {
              "MunifTanjim/nui.nvim",
              "nvim-tree/nvim-web-devicons",
            },
        },

        -- Syntax and Parsers
        { 'taku25/USX.nvim', lazy=false }, -- Syntax highlighting
        {
          'romus204/tree-sitter-manager.nvim',
          opts = {
            ensure_installed = { "cpp", "ushader", "verse" },
            highlight        = { "cpp", "ushader", "verse" },
            border           = "rounded",
            languages = {
              cpp = {
                install_info = {
                  url              = "https://github.com/taku25/tree-sitter-cpp",
                  use_repo_queries = true,
                },
              },
              ushader = {
                install_info = {
                  url              = 'https://github.com/taku25/tree-sitter-unreal-shader',
                  use_repo_queries = true,
                },
              },
              verse = {
                install_info = {
                  url              = 'https://github.com/taku25/tree-sitter-verse',
                  use_repo_queries = true,
                },
              },
            },
          },
          config = function(_, opts)
            vim.filetype.add({
              extension = {
                verse = "verse",
                usf   = "ushader",
                ush   = "ushader",
              },
            })
            require("tree-sitter-manager").setup(opts)
            local group = vim.api.nvim_create_augroup('MyTreesitter', { clear = true })
            vim.api.nvim_create_autocmd('FileType', {
              group    = group,
              pattern  = opts.highlight,
              callback = function(args)
                vim.treesitter.start(args.buf)
              end,
            })
          end,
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

### blink-cmp (Optional but Recommended)

Add this configuration to enable intelligent Unreal Engine C++ completion.

```lua
{ -- Autocompletion
  'saghen/blink.cmp',
  build = 'cargo build --release',
  lazy = true,
  event = { "InsertEnter", "CmdLineEnter" },
  dependencies = {
    "rafamadriz/friendly-snippets",
    {
        "L3MON4D3/LuaSnip",
         config = function()
            require("luasnip.loaders.from_vscode").lazy_load()
          end,
    },
    "folke/lazydev.nvim",
    {
        'taku25/blink-cmp-unreal',
    },
  },
  opts = {
      keymap = {
        preset = "super-tab",
      },
      completion = {
        trigger = {
            show_in_snippet = false,
        },
        list = {
            selection = {
                preselect = false
            },
        },
        documentation = {
          auto_show = true
        }
      },
      sources = {
          default = {
              "snippets", "lsp", "path", "buffer", "lazydev", "unreal",
          },
          providers = {
              lazydev = {
                name = "LazyDev",
                module = "lazydev.integrations.blink",
                score_offset = 100,
              },
             unreal = {
                module = 'blink-cmp-unreal',
                name = 'unreal',
                score_offset = 10,
             },
          },
      },
      snippets = { preset = "luasnip" },
  },
  opts_extend = { "sources.default" },
}
```
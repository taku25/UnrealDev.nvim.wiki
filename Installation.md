# Installation

`UnrealDev.nvim` is designed to be easily installed using modern plugin managers like [[lazy.nvim](https://github.com/folke/lazy.nvim)](https://github.com/folke/lazy.nvim).

The main advantage of this wrapper plugin is that you only need to add `UnrealDev.nvim` and list the components you want in its `dependencies`.

### Requirements

  * Neovim (v0.11.3 or later recommended)
  * [[UNL.nvim](https://github.com/taku25/UNL.nvim)](https://github.com/taku25/UNL.nvim) (This is a required dependency)

### Using lazy.nvim

Here is a recommended setup using `lazy.nvim`. This example includes all major components.

```lua
return {
    'taku25/UnrealDev.nvim',
    -- Trigger loading on C++ file types or the UDEV command
    ft = { "cpp", "c" }, 
    cmd = { "UDEV" }, 
    
    dependencies = {
        -- Recommended UI plugins
        "j-hui/fidget.nvim",
        "nvim-telescope/telescope.nvim",

        -- Core UnrealDev plugins
        { 'taku25/UNL.nvim', lazy=false}, -- Required
        'taku25/UEP.nvim',
        'taku25/UBT.nvim',
        'taku25/UCM.nvim',
        'taku25/USH.nvim',
        'taku25/ULG.nvim',
        'taku25/neo-tree-unl.nvim',
        'taku25/blink-cmp-unreal',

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
                    revision  = '89f3408b2f701a8b002c9ea690ae2d24bb2aae49',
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
        -- You can configure individual plugins here
        -- require('uep').setup { ... }
        -- require('ubt').setup { ... }
    end
}
```
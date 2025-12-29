# インストール

`UnrealDev.nvim` は [lazy.nvim](https://github.com/folke/lazy.nvim) のようなモダンなプラグインマネージャーを使って簡単にインストールできるように設計されています。

このラッパープラグインの主な利点は、`UnrealDev.nvim` を追加し、必要なコンポーネントをその `dependencies` にリストするだけでよい点です。

### 前提条件

  * Neovim v0.11.3 以上
  * [**UNL.nvim**](https://github.com/taku25/UNL.nvim) (**必須**)
  * [**kkharji/sqlite.lua**](https://github.com/kkharji/sqlite.lua) (**必須**)
  * [fd](https://github.com/sharkdp/fd) (**プロジェクトのスキャンに必須**)
  * [rg](https://github.com/BurntSushi/ripgrep) (**プロジェクトのGrepに必須**)
  * **オプション (完全な体験のために、導入を強く推奨):**
      * **UI (Picker):**
          * [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)
          * [fzf-lua](https://github.com/ibhagwan/fzf-lua)
      * **UI (Tree View):**
          * [**neo-tree.nvim**](https://github.com/nvim-neo-tree/neo-tree.nvim)
          * [**neo-tree-unl.nvim**](https://github.com/taku25/neo-tree-unl.nvim) (`:UEP tree`, `:UEP module_tree` コマンドの利用に**必須**)



### lazy.nvim を使用する場合

`lazy.nvim` を使用した推奨セットアップ例です。この例には、すべての主要なコンポーネントが含まれています。

```lua
return {
    'taku25/UnrealDev.nvim',
    -- C++ファイルタイプまたはUDEVコマンドでロードをトリガー
    ft = { "cpp", "c" }, 
    cmd = { "UDEV" }, 
    
    dependencies = {
        -- 推奨UIプラグイン
        "j-hui/fidget.nvim",
        "nvim-telescope/telescope.nvim",

        -- コア UnrealDev プラグイン
        { 'taku25/UNL.nvim', lazy=false}, -- 必須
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

        -- シンタックスとパーサー
        { 'taku25/USX.nvim', lazy=false }, -- シンタックスハイライト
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
    }
    config = function()
        require("UnrealDev").setup({})
        -- ここで個別のプラグイン設定が可能です
        -- require('uep').setup { ... }
        -- require('ubt').setup { ... }
    end
}
```
neo-tree-unl 
```lua 
  { -- neo-tree 本体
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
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
        { 
            'taku25/UNL.nvim', 
            lazy=false,
            build = "cargo build --release --manifest-path scanner/Cargo.toml"
        }, -- 必須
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

        -- シンタックスとパーサー
        { 'taku25/USX.nvim', lazy=false }, -- シンタックスハイライト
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
    }
    config = function()
        require("UnrealDev").setup({})
        -- ここで個別のプラグイン設定が可能です
        -- require('uep').setup { ... }
        -- require('ubt').setup { ... }
    end
}
```
### blink-cmp (オプションですが推奨)

Unreal Engine C++ のインテリジェントな補完を有効にするには、この設定を追加してください。

```lua
{ -- 自動補完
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
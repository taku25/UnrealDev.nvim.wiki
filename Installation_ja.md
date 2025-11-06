---

### `Installation_ja.md` (インストール)

```markdown
# インストール

`UnrealDev.nvim` は [lazy.nvim](https://github.com/folke/lazy.nvim) のようなモダンなプラグインマネージャーを使って簡単にインストールできるように設計されています。

このラッパープラグインの主な利点は、`UnrealDev.nvim` を追加し、必要なコンポーネントをその `dependencies` にリストするだけでよい点です。

### 前提条件

* Neovim (v0.11.3 以降を推奨)
* [UNL.nvim](https://github.com/taku25/UNL.nvim) (必須の依存関係です)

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
        'taku25/UEP.nvim',
        'taku25/UBT.nvim',
        'taku25/UCM.nvim',
        'taku25/USH.nvim',
        'taku25/ULG.nvim',
        'taku25/neo-tree-unl.nvim',
        'taku25/blink-cmp-unreal',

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
    }
    config = function()
        -- ここで個別のプラグイン設定が可能です
        -- require('uep').setup { ... }
        -- require('ubt').setup { ... }
    end
}
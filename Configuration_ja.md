### `Configuration_ja.md` (設定)

```markdown
# 設定 (Configuration)

`UnrealDev.nvim` は、 **[UNL.nvim](UNL.nvim_ja)** によって提供される設定システムを活用します。

設定は、Neovimのグローバル設定ファイルで行うか、またはUnreal Engineプロジェクトのルートに配置した `.unlrc.json` ファイルを使用してプロジェクト単位で行うことができます。

### グローバル設定 ( `init.lua` 内)

`lazy.nvim` の `config` ブロック、またはプラグイン設定を管理している場所で、各プラグインの `setup()` 関数にオプションを渡すことができます。

```lua
-- 例: UEP.nvim と USH.nvim を設定する
config = function()
    require('uep').setup {
        -- 自動検出が失敗する場合にエンジンパスを手動で指定
        engine_path = "C:/Program Files/Epic Games/UE_5.4",
        
        -- その他のUEPオプション...
    }
    
    require('ubt').setup {
        -- エンジンパスを手動で指定
        engine_path = "C:/Program Files/Epic Games/UE_5.4",
        
        -- その他のUSHオプション...
    }
    
    -- 他プラグインの設定...
    require('ubt').setup { ... }
    require('ulg').setup { ... }
end
プロジェクト固
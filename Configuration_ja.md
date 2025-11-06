### `Configuration_ja.md` (設定)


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
```

### プロジェクト固有の設定 (.ubtrc.json, .unlrc.json)
プロジェクトごとに変更が必要な設定については、プロジェクトのルートディレクトリ（.uproject ファイルがある場所）に .ubtrcなどのように各プラグインの名前を付けたrcファイルを作成する、または設定ファイルを各プラグインで共通にしたい場合は .unlrcなどのファイル名にして各プラグインの設定ファイルでファイル名を指定することで共通のファイル設定ファイルを使うことができるようになります。

```lua
opts = {
  project = {
    localrc_filename = ".ubtrc",
  }
}
```

これは、パスやプロジェクト固有の動作を管理するための推奨される方法です。このファイルの設定は、グローバル設定を上書きします。

```JSON

{
  "engine_path": "D:/CustomEngineBuilds/UE_5.4_Source",
  "logging": {
    "level": "info",
    "echo": { "level": "warn" },
    "notify": { "level":  "error", "prefix":  "[UDEV]" },
    "file": { "enable": true, "max_kb":  512, "rotate": 3, "filename": "udev.log" },
    "perf": { "enabled": false, "patterns": { "^refresh" }, "level":  "trace" },
  },
}
```
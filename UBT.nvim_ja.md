# UBT.nvim (Unreal Build Tool)

**UBT.nvim** は、Unreal Engine のビルド、ヘッダー生成（UHT）、`compile_commands.json` 生成、プロジェクトファイル生成、静的解析といった機能を、Neovimから直接、非同期で実行するためのプラグインです。

`UBT.nvim` は `UnrealDev.nvim` スイートの一部であり、[UNL.nvim](UNL.nvim_ja) による強力な設定システム（グローバル設定と `.unlrc.json` によるプロジェクト固有設定）をサポートしています。

[ここに UBT.nvim の代表的な動作（ビルド進捗が fidget.nvim で表示される様子など）のスクリーンショット/GIFを挿入]

---

## 💡 主な機能 (Features)

* **非同期実行**:
    * Neovimの標準機能（`vim.fn.jobstart`）のみを使用し、Unreal Build Tool (UBT) をバックグラウンドで非同期に実行します。
* **柔軟な設定システム**:
    * [UNL.nvim](UNL.nvim_ja) をベースにしており、グローバル設定に加え、プロジェクトルートの `.unlrc.json` ファイルによるプロジェクト固有設定の上書きが可能です。
* **リッチなUIフィードバック**:
    * `fidget.nvim` と連携し、リアルタイムでビルドの進捗を表示します。(オプション)
* **統一されたUIピッカー**:
    * `telescope.nvim` や `fzf-lua` を自動で認識し、統一された操作感を提供します。(オプション)
    * ビルドエラーや警告をファジー検索し、プレビューで確認後、Enterキー一発で該当ファイル・行へジャンプできます。
    * ビルドターゲットの選択も、使い慣れたUIピッカーから行えます。
* **差分更新による高速化**:
    * Unreal Header Tool (GenHeader) 実行時にマニフェストファイル (`.uhtmanifest`) を自動で検出し、差分更新を利用して高速なヘッダー生成を実現します。

---

## 🔧 必要要件 (Requirements)

* Neovim v0.11.3 以上
* [UNL.nvim](UNL.nvim_ja) (必須)
* `telescope.nvim` (オプション)
* `fzf-lua` (オプション)
* `fidget.nvim` (オプション)
* Unreal Build Tool が利用可能な環境 (`dotnet` コマンドなど)
* Visual Studio 2022 (Clangツールチェインを含む)
* Windows (現在、他のOSでの動作確認は行っていません)

---

## 🚀 インストール (Installation)

`lazy.nvim` を使用する場合：
`UNL.nvim` が必須の依存関係です。`lazy.nvim` がこれを自動で解決します。

```lua
-- lua/plugins/ubt.lua
return {
  'taku25/UBT.nvim',
  -- UBT.nvim は UNL.nvim に依存しています。
  dependencies = { 'taku25/UNL.nvim' },
  
  -- もしautocmd（自動化）を使う場合は、即時読み込みを推奨します。
  -- lazy = false,
  
  opts = {
    -- ここに設定を記述します (詳細は後述)
  }
}
````

-----

## ⚙️ 設定 (Configuration)

`setup()` 関数（または `lazy.nvim` の `opts`）にテーブルを渡すことで、プラグインの挙動をカスタマイズできます。

### グローバル設定 (init.lua や ubt.lua の opts)

以下は、すべてのオプションと、そのデフォルト値です。

```lua
{
  -- ビルドターゲットの定義プリセット
  presets = {
    -- デフォルトで Win64 用のプリセットが用意されています。
    -- 例: { name = "LinuxShipping", Platform = "Linux", IsEditor = false, Configuration = "Shipping" },
  },

  -- :UBT Build や :UBT GenCompileDB でターゲット名を省略した際のデフォルト
  preset_target = "Win64DevelopWithEditor",

  -- :UBT Lint でlinterタイプを省略した際のデフォルト
  lint_type = "Default",
  
  -- 通常は自動検出されますが、エンジンのパスを明示的に指定したい場合に使用します
  engine_path = nil,

  -- UBTが診断ログ（エラーや警告）を書き出すファイル名
  progress_file_name = "progress.log",

  -- ===== UIとロギング設定 (UNL.nvimから継承) =====
  
  -- UIピッカー（Telescope, fzf-luaなど）の挙動設定
  ui = {
    picker = {
      mode = "auto", -- "auto", "telescope", "fzf_lua", "native"
      prefer = { "telescope", "fzf_lua", "native" },
    },
    progress = {
      mode = "auto", -- "auto", "fidget", "window", "notify"
    },
  },

  -- ログ出力の詳細設定
  logging = {
    level = "info", -- ログファイルに書き込む最低レベル
    echo = { level = "warn" },
    notify = { level = "error", prefix = "[UBT]" },
    file = { 
      enable = true, 
      filename = "ubt.log", -- プラグイン全体の動作ログ
    },
  },
}
```

### プロジェクト固有の設定 (`.unlrc.json`)

プロジェクトのルートディレクトリ（`.uproject` ファイルがある場所）に `.unlrc.json` ファイルを作成することで、そのプロジェクトだけで有効な設定を定義できます。この設定はグローバル設定よりも優先されます。

**例: `.unlrc.json`**

```json
{
  "preset_target": "LinuxShipping",
  "engine_path": "D:/UE_Custom/UE_5.4_Linux",
  "presets": [
    {
      "name": "LinuxShipping",
      "Platform": "Linux",
      "IsEditor": false,
      "Configuration": "Shipping"
    }
  ]
}
```

-----

## ⚡ コマンド (Commands)

コマンドは、Unreal Engineプロジェクトのディレクトリ内で実行してください。

### **:UBT build[\!] [ターゲット名]**

プロジェクトをビルドします。

  * `[ターゲット名]` を省略すると、`preset_target` で設定されたデフォルトターゲットを使用します。
  * `!` 付き (`:UBT build!`) で実行すると、UIピッカー（Telescope/fzf-lua）を起動し、ビルドターゲットを選択できます。

[ここに `:UBT build!` を実行し、Telescope や fzf-lua でターゲットを選択しているスクリーンショットを挿入]

[ここに `:UBT build` 実行中に fidget.nvim で進捗が表示されているスクリーンショットを挿入]

### **:UBT run[\!]**

プロジェクトを実行します。

  * `!` 付き (`:UBT run!`) で実行すると、UIピッカーを起動し、プリセットに応じたバイナリまたはエディタを起動します。

### **:UBT genheader[\!] [ターゲット名] [モジュール名]**

Unreal Header Tool (UHT) を実行してヘッダーファイルを生成します。

  * `!` 付き (`:UBT genHeader!`) でUIピッカーを起動します。
  * `[モジュール名]` はオプションです。

### **:UBT gencompiledb[\!] [ターゲット名]**

`compile_commands.json` を生成します。LSP（clangdなど）のために必要です。

  * `!` 付き (`:UBT genCompileDB!`) でUIピッカーを起動します。

[ここに `:UBT genCompileDB` 実行中に fidget.nvim で進捗が表示されているスクリーンショットを挿入]

### **:UBT diagnostics**

直近のビルドで発生したエラーや警告をUIピッカーで表示します。

  * 項目を選択して `Enter` を押すと、該当ファイル・行へジャンプできます。

[ここに `:UBT diagnostics` を実行し、Telescope や fzf-lua でエラー一覧を表示・プレビューしているスクリーンショットを挿入]

### **:UBT genproject**

Visual Studioなどのプロジェクトファイル（`.sln` など）を生成します。

### **:UBT lint [linterタイプ] [ターゲット名]**

静的解析を実行します。

-----

## 💓 UIピッカー連携 (Telescope / fzf-lua)

UBT.nvimは、設定に応じて `telescope.nvim` や `fzf-lua` を自動で利用します。
UIピッカーは、以下のコマンドの `bang` 版 (`!`) を実行するか、`Diagnostics` コマンドを実行することで開くことができます。

  * `:UBT build!` (ビルドターゲット選択)
  * `:UBT run!` (実行ターゲット選択)
  * `:UBT genheader!` (ヘッダー生成ターゲット選択)
  * `:UBT gencompiledb!` (CompileDB生成ターゲット選択)
  * `:UBT diagnostics` (エラー/警告の診断)

-----

## 🤖 API & 自動化 (Automation Examples)

`UBT.nvim` は Lua API を提供しているため、`autocmd` と組み合わせることで開発ワークフローを効率化できます。

### プロジェクトルートへ自動で移動

Unreal Engineのソースファイルを開いたとき、自動的にカレントディレクトリをそのファイルのプロジェクトルート（`.uproject` があるディレクトリ）に変更します。

```lua
-- init.lua or any setup file
local ubt_auto_cd_group = vim.api.nvim_create_augroup("UBT_AutoCD", { clear = true })
vim.api.nvim_create_autocmd("BufEnter", {
  group = ubt_auto_cd_group,
  pattern = { "*.cpp", "*.h", "*.hpp", "*.cs" },
  callback = function(args)
    local ok, ubt_api = pcall(require, "UBT.api")
    if not (ok and ubt_api) then return end
    
    local project_root = ubt_api.find_project_root(args.file)
    if project_root and project_root ~= vim.fn.getcwd() then
      vim.cmd.cd(project_root)
    end
  end,
})
```

### 保存時にプロジェクトファイルを自動更新

C++ヘッダーファイル (`.h`) やソースファイル (`.cpp`) を保存した際に、自動的に `:UBT GenProject` を実行します。

*注意: ビルドなどの重い処理をフックすると、パフォーマンスに影響を与える可能性があります。*

```lua
-- init.lua or any setup file
local ubt_auto_gen_proj_group = vim.api.nvim_create_augroup("UBT_AutoGenerateProject", { clear = true })
vim.api.nvim_create_autocmd("BufWritePost", {
  group = ubt_auto_gen_proj_group,
  pattern = { "*.cpp", "*.h", "*.hpp" },
  callback = function()
    local ok, ubt_api = pcall(require, "UBT.api")
    if not (ok and ubt_api) then return end
    
    if ubt_api.find_project_root(vim.fn.getcwd()) then
      ubt_api.gen_project()
    end
  end,
})
```

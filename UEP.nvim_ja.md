
# UEP.nvim (Unreal Engine Project)

**UEP.nvim** は、`.uproject` ファイルとモジュールの依存関係をインテリジェントに解析し、Unreal Engine 開発におけるファイルナビゲーションや検索を劇的に高速化するプラグインです。

`UEP.nvim` は `UnrealDev.nvim` スイートの一部であり、[UNL.nvim](UNL.nvim_ja) による設定管理（`.unlrc.json`）をサポートしています。

[ここに UEP.nvim の動作を示す代表的なスクリーンショットを挿入 (例: :UEP files の実行画面)]

---

## 💡 主な機能 (Features)

* **高速なファイル検索**:
    * プロジェクト（ゲーム、エンジン、プラグイン）内の全ファイルを対象にした、超高速なファジー検索を提供します。
* **インテリジェントGrep**:
    * ゲームコードとエンジンコードを横断した検索や、特定のモジュールに絞った高速なGrepが可能です。
* **キャッシュシステム**:
    * プロジェクト構造を解析した結果をキャッシュすることで、2回目以降の検索や起動を高速化します。
* **モジュール中心設計**:
    * UEのモジュール（`Build.cs`）を認識し、モジュール単位での操作（Grep、ファイル検索など）をサポートします。

---

## 🛠️ コマンド (Commands)

### :UEP files
プロジェクト（ゲーム、エンジン、プラグイン）に関連するすべてのファイルをTelescopeやfzf-luaなどのUIピッカーで高速に検索します。

`:`UEP files`

[ここに `:UEP files` を実行し、ファイルが一覧されているスクリーンショットを挿入]

---

### :UEP Grep
指定したスコープ（ゲーム、エンジン、または全モジュール）に対してGrep検索を実行します。

* `:`UEP Grep Engine <検索語>`: ゲームとエンジンの両方を検索
* `:`UEP Grep Game <検索語>`: ゲームモジュールのみを検索
* `:`UEP Grep All <検索語>`: 読み込まれた全モジュールを検索

[ここに `:UEP Grep Engine UCLASS` などを実行した結果のスクリーンショットを挿入]

---

### :UEP GrepModule
特定のモジュール（複数指定可）に絞ってGrep検索を実行します。非常に高速です。

`:`UEP GrepModule GameplayAbilities <検索語>`

[ここに `:UEP GrepModule` の実行結果のスクリーンショットを挿入]

---

### :UEP cache
プロジェクトのキャッシュ情報を管理します。

* `:`UEP cache refresh`: プロジェクト構造を再スキャンし、キャッシュを更新します。ファイルを追加/削除した際に使用します。
* `:`UEP cache cleanup`: 現在のプロジェクトのキャッシュをすべて削除します。
* `:`UEP cache purge`: 特定のコンポーネント（Game, Engine, Plugin）のファイルキャッシュのみを削除します。

---

### :UEP cd
Neovimのカレントディレクトリをプロジェクトのルート（`.uproject` ファイルがある場所）に移動します。

`:`UEP cd`

---

## ⚙️ 設定 (Configuration)

設定は `UnrealDev.nvim` の `config` ブロック、またはプロジェクトルートの `.unlrc.json` ファイルで行います。

### グローバル設定 (init.lua)

```lua
-- lazy.nvim の config ブロック内など
require('uep').setup {
    -- エンジンパス（通常は自動検出されますが、手動指定も可能）
    engine_path = nil, 

    -- キャッシュファイルの保存場所
    cache_path = vim.fn.stdpath("cache") .. "/uep_cache",
    
    -- 使用するUIピッカー ('telescope', 'fzf-lua', 'fzf', 'default', または 'auto')
    ui_picker = "auto", 

    -- 検索結果からジャンプする際の挙動 (e.g., 'vsplit', 'split', 'tabnew')
    jump_action = "vsplit",

    -- files コマンドで無視するディレクトリやパターン
    ignore_dirs = { ".git", ".nvim", ".vscode", "Binaries", "Intermediate", "DerivedDataCache" },
    ignore_patterns = { "%.pdb$", "%.suo$" },
}
````

### プロジェクト固有設定 (.unlrc.json)

プロジェクトのルートに置くことで、そのプロジェクトでのみ有効な設定を定義できます。

```json
{
    "engine_path": "D:/MyCustomEngine/UE_5.4",
    "uep": {
        "cache_path": ".nvim/uep_cache",
        "ignore_patterns": [ "%.log$", "MySpecificFile.cpp" ]
    }
}
```

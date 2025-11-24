# 使い方ガイド

UnrealDev.nvim スイートを使用した、Unreal Engine 開発の推奨ワークフローを紹介します。

## 🚀 ワークフロー概要

1.  **インデックス**: プロジェクト構造を解析 (`:UEP refresh`)
2.  **ナビゲーション**: 論理ツリー、検索、定義ジャンプで移動
3.  **コーディング**: インクルード開き、ヘッダー/ソース切替、クラス作成
4.  **アセット連携**: Blueprintの参照状況を確認 (`UEA`)
5.  **デバッグ**: 設定不要で即デバッグ開始 (`:UDB run_debug`)
6.  **スマートビルド**: エディタ起動状況に応じて「ビルド」か「Live Coding」を自動判定

-----

## Step 1: プロジェクトのインデックス

まず最初に、Unreal Engine プロジェクトのルートで以下のコマンドを実行します。

```vim
:UEP refresh
```

これは **最も重要なコマンド** です。プロジェクト全体をスキャンし、モジュール構造を解析し、インテリジェントなキャッシュを構築します。
このキャッシュは、後のファイル検索、ツリー表示、デバッグ設定の自動生成など、すべての基盤となります。

## Step 2: コードのナビゲーション

キャッシュ構築後、好みのスタイルでプロジェクトをナビゲートできます。

### A. 専用サイドパネル (:UNX toggle)

`UNX.nvim` を使用すると、Unreal Engine 専用の論理ビュー（Game, Plugins, Engine）でプロジェクトを表示できます。

```vim
:UNX toggle
```

### B. Neo-tree Integration

これまで通り `neo-tree.nvim` を愛用している方は、`neo-tree-unl` ソースを引き続き利用可能です。

```vim
:UEP tree
```

### C. 高速ファイル検索 (:UEP files)

ファイル名がわかっている場合はピッカーが最速です。

```vim
:UEP files
```

### 💡 Pro Tip: 高度な移動

以下のキーマップを設定すると、カーソル位置のファイルや定義へ瞬時に移動できます。

```lua
-- カーソル下のインクルードファイルを開く (標準の 'gf' を強化)
vim.keymap.set('n', '<leader>gf', require('UEP.api').open_file, { noremap = true, silent = true })

-- 先行宣言(Forward Declaration)であっても、実体の定義へジャンプ
vim.keymap.set('n', 'gd', require('UEP.api').goto_definition, { noremap = true, silent = true })
```

## Step 3: コーディング支援 

### ヘッダー ⇔ ソースの切り替え

C++ 開発で頻繁に行う `.h` と `.cpp` の行き来は、APIを使ってワンキーで実行できるように設定するのがおすすめです。

```lua
-- ヘッダーとソースファイルを交互に切り替え (<leader>a : Alternate)
vim.keymap.set("n", "<leader>a", function()
  require("UnrealDev.api").switch_file()
end, { noremap = true, silent = true })
```

### クラスの作成と管理

C++ クラスの作成は `UCM.nvim` が担当します。

```vim
:UCM new
```

ウィザード形式で「親クラス」「クラス名」「保存先」を選択するだけで、ボイラープレート済みのファイルを生成します。`UNX` や `neo-tree` 上で `a` (Add), `d` (Delete) キーを使っても操作可能です。

## Step 4: アセットとの連携

`UEA.nvim` により、エディタを開かずにアセットの参照状況を把握できます。

  * **CodeLens**: C++ クラスの行頭に「継承しているBP数」や「参照数」が表示されます。
  * **参照ジャンプ**: CodeLens を実行すると、そのクラスを使用している具体的なアセットパスが一覧表示されます。

## Step 5: デバッグと実行

`UDB.nvim` により、`launch.json` の設定は一切不要です。

```vim
:UDB run_debug
```

このコマンド一発で、ビルド済みバイナリの特定、適切な引数の付与、`nvim-dap` の起動までを自動で行います。

  * **ターゲット変更**: `:UDB run_debug!`（Bang付き）を実行すると、「Editor」か「Standalone Game」かを選択できます。

## Step 6: スマートビルド & Live Coding

ここが開発効率を上げる最大のポイントです。
通常は「ビルド (`:UBT build`)」と「Live Coding (`:ULG ...`)」を使い分ける必要がありますが、**「エディタが起動していれば Live Coding、そうでなければ通常ビルド」** という判断を自動化する設定をお勧めします。

以下の設定を `init.lua` 等に追加することで、`Ctrl + s` ひとつで最適なビルドプロセスが走るようになります。

### 💡 Recommended Config: スマートビルド

```lua
-- <C-s>: エディタ起動中は Live Coding、停止中は UBT Build を自動分岐
vim.keymap.set("n", "<C-s>", function()
  require("UnrealDev.api").is_process_running({
    process_name = "UnrealEditor",
    on_complete = function(is_running)
      if is_running == false then
        -- エディタが起動していない -> 通常のビルドを実行
        print("🚀 Starting UBT Build...")
        require("UnrealDev.api").build({})
      else
        -- エディタが起動している -> Live Coding を実行
        print("🔥 Triggering Live Coding...")
        require("UnrealDev.api").remote_command("livecoding.compile")
      end
    end
  })
end, { noremap = true, silent = true })
```

この設定により、エディタを立ち上げたままコードを修正し、`Ctrl+s` を押すだけで瞬時に変更を反映（ホットリロード）させる高速なイテレーションが可能になります。
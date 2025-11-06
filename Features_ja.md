# 機能 (Features)

`UnrealDev.nvim` 自体はラッパープラグインです。その主な機能は、Neovim用のUnreal Engine開発スイート全体のインストールと管理を簡素化することです。

実際の開発機能は、コンポーネントとなる各プラグインによって提供されます。

### プラグイン別の主な機能

* **[UEP.nvim](UEP.nvim_ja)** (プロジェクト管理)
    * 超高速なファイル検索 (`:UEP files`)。
    * プロジェクト横断型のインテリジェントなGrep (`:UEP Grep Engine <SearchTerm>`)。
    * モジュール固有のGrep (`:UEP GrepModule <ModuleName> <SearchTerm>`)。
    * キャッシュ管理 (`:UEP refresh`, `:UEP cleanup`)。

* **[UBT.nvim](UBT.nvim_ja)** (ビルドツール)
    * ビルド、クリーン、プロジェクトファイル生成タスクを非同期で実行。
    * ビルドターゲットを選択するためのUIピッカー (Telescope/fzf-lua)。
    * `fidget.nvim` を利用した進捗フィードバック。

* **[UCM.nvim](UCM.nvim_ja)** (クラス管理)
    * テンプレートに基づいた新しいUEクラス (`.h`/`.cpp`) の追加。
    * 既存クラスの削除。
    * 親クラスを選択するためのUI（ヘッダープレビュー付き）。

* **[ULG.nvim](ULG.nvim_ja)** (ログビューア)
    * リアルタイムのログ監視 (`:ULG start`)。
    * UBTと統合し、ビルドログを表示。
    * ログのエラーから直接ソースコードのファイル/行へジャンプ。
    * エディタ内でリモートコマンド（例: `livecoding.compile`, `stat fps`）を実行。
    * カテゴリや正規表現による強力なフィルタリング。

* **[USH.nvim](USH.nvim_ja)** (シェル)
    * Unreal `ushell` との永続的な非同期セッション。
    * Neovimからコマンド (`.build`, `.cook`, `.run`) を実行。
    * 設定可能な出力（例: ULG.nvim や `vim.notify` への送信）。

* **[USX.nvim](USX.nvim_ja)** (シンタックス)
    * `tree-sitter-unreal-cpp` と `tree-sitter-unreal-shader` のためのシンタックスハイライトファイルを提供。
    * Unreal固有のマクロ（例: `UCLASS`, `UPROPERTY`）やシェーダーファイル（`.ush`, `.usf`）をハイライト。

* **[neo-tree-unl.nvim](neo-tree-unl.nvim_ja)** (エクスプローラー)
    * `neo-tree.nvim` のために、Unrealプロジェクトの構造を理解したIDEライクなソリューションエクスプローラービューを提供。
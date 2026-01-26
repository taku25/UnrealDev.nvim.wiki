# UnrealDev.nvim Wikiへようこそ！

<table>
  <tr>
   <td><div align=center><img width="100%" alt="Main Image" src="https://github.com/user-attachments/assets/7e45b964-820b-4bc4-8643-8b8f160e1306" /></div></td>
   </tr>
</table>

**UnrealDev.nvim** は、Unreal Engine (UE) 開発を効率化するために設計された、Neovim向けの統合ラッパープラグインです。

UE開発に強力な機能を提供する一連のプラグイン群のセットアップと管理を簡素化し、Neovim内に一貫した開発環境を提供します。このプラグインは、UE開発に必要なすべてのツールを簡単にインストールし、設定するための中央ハブとして機能します。

### 主要なコンポーネント

`UnrealDev.nvim` は、以下の主要なプラグインをバンドルし、管理します。

* **[UNL.nvim](UNL.nvim_ja)**: (必須) すべての関連プラグインに共有機能と設定管理を提供するコアライブラリ。
* **[UEP.nvim](UEP.nvim_ja)**: `.uproject` ファイルを解析し、インテリジェントなプロジェクトナビゲーション、ファイル検索、Grep機能を提供します。
* **[UEA.nvim](UEA.nvim_ja) C++クラスがどのBlueprintアセットから使用されているかを検索します
* **[UBT.nvim](UBT.nvim_ja)**: ビルドやプロジェクトファイル生成など、Unreal Build Tool (UBT) のタスクを非同期で実行します。
* **[UCM.nvim](UCM.nvim_ja)**: Neovimから直接Unreal Engineのクラス作成（追加/削除）を管理します。
* **[ULG.nvim](ULG.nvim_ja)**: UEのログ、ビルドログ、ライブコーディングのステータスを表示する強力なログビューアです。
* **[USH.nvim](USH.nvim_ja)**: UEのインタラクティブシェル (`ushell`) とNeovim内から連携します。
* **[USX.nvim](USX.nvim_ja)**: Unreal C++ とシェーダーのための強化されたシンタックスハイライトを提供する専用プラグインです。
* **[UNX.nvim](UNX.nvim_ja)**: プロジェクト構造、クラス シンボル、パフォーマンスの詳細をナビゲートするための専用のサイド パネル エクスプローラー。
* **[UDB.nvim](UDB.nvim_ja)**: nvim-dap を利用した Unreal Engine 用のデバッガ。
* **[blink-cmp-unreal](blink-cmp-unreal_ja)**: blink-cmp 用の補完ソース。Unreal Engine C++ に特化したインテリジェントな補完候補を提供します。

* **(依存パーサー)**: [tree-sitter-unreal-cpp](tree-sitter-unreal-cpp_ja) や [tree-sitter-unreal-shader](tree-sitter-unreal-shader_ja) など、正確なコード解析のためのパーサーを含みます。

### はじめに

1.  **[インストール](Installation_ja)**: `UnrealDev.nvim` とその依存関係のインストール方法を学びます。
2.  **[設定](Configuration_ja)**: あなたのワークフローに合わせてプラグインとコンポーネントを設定します。
3.  **[使い方](UsageGuide_ja)**: プラグインのコマンドや機能の使用方法ガイド。
3.  **[機能](Features_ja)**: バンドルされているプラグインの機能を確認します。
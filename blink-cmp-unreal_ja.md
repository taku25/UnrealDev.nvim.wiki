# blink-cmp-unreal

**blink-cmp-unreal** は、[blink-cmp](https://github.com/saghen/blink.cmp) 用の補完ソースです。LSP (Language Server Protocol) に頼ることなく、Unreal Engine C++ 開発に特化したインテリジェントな補完候補を提供します。

[UEP.nvim](UEP.nvim_ja) が生成するプロジェクトデータベースと、[tree-sitter-unreal-cpp](tree-sitter-unreal-cpp_ja) の正確な解析機能を活用し、文脈に応じた補完を実現します。

[English](blink-cmp-unreal.md) | [日本語 (Japanese)](blink-cmp-unreal_ja.md)

---

## ✨ 機能 (Features)

*   **LSP不要のインテリジェント補完**: `clangd` のようなフル機能のLSPサーバーのオーバーヘッドや設定なしで、Unreal Engine C++ クラス、マクロ、プロパティの正確な補完候補を提供します。
*   **文脈認識 (Context Awareness)**:
    *   **オーバーライド補完**: ヘッダーファイル (`.h`) 内で、親クラスからオーバーライド可能な関数を賢く提案します。
    *   **リフレクションマクロ補完**: `UPROPERTY`、`UFUNCTION`、`UCLASS` などのリフレクションマクロ内で、有効な指定子 (Specifier) を提案します。
    *   **Super呼び出し補完**: ソースファイル (`.cpp`) での実装時、適切な `Super::Function()` 呼び出しを提案します。
    *   **BindWidget補完**: ポインタプロパティに対して `BindWidget` メタ指定子を提案し、UMG開発を支援します。
*   **データベース統合**: `UEP.nvim` によって作成されたSQLiteデータベースを利用してプロジェクト全体のシンボル情報にアクセスし、コードベースの最新の状態に基づいた補完を提供します。
*   **Tree-sitter駆動**: `tree-sitter-unreal-cpp` を使用して、カーソルがクラス定義内、マクロ内、関数本体内のどこにあるかなど、コード構造を正確に理解します。

## 🔧 要件 (Requirements)

*   [blink.cmp](https://github.com/saghen/blink.cmp)
*   [UEP.nvim](UEP.nvim_ja) (および `UNL.nvim`、`sqlite.lua` を含むその依存関係)
*   [tree-sitter-unreal-cpp](tree-sitter-unreal-cpp_ja) (`tree-sitter-manager` で設定済みであること)

## 🚀 インストールと設定

`blink-cmp` 設定に `blink-cmp-unreal` を追加する方法の詳細は、[インストール](Installation_ja#blink-cmp-オプションですが推奨) ページを参照してください。

## ⚡ 使い方

インストールと設定が完了すると、`blink-cmp-unreal` は適切な文脈で自動的に提案を提供します。

*   **オーバーライド**: ヘッダーファイルのクラス定義内で関数名を入力するか、入力を開始すると、親クラスのオーバーライド可能な関数が表示されます。
*   **マクロ**: `UPROPERTY(...)`、`UFUNCTION(...)` などの内部では、有効な指定子（例：`BlueprintReadWrite`、`EditAnywhere`）が表示されます。
*   **Super呼び出し**: `.cpp` ファイルの関数実装内で `Super::` と入力し始めると、有効な親クラスの関数呼び出しが表示されます。

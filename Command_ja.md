
# コマンド体系 (Commands)

`UnrealDev.nvim` は、スイートに含まれるすべてのプラグイン（`UEP`, `UBT`, `UCM`, `ULG` など）のコマンドを、共通の **`:UDEV`** プレフィックスで実行できるように統一します。

これにより、ユーザーは各プラグインのプレフィックスを覚える必要がなく、`:UDEV` だけで全ての機能にアクセスできます。

-----

## 2つの主なルール

`UnrealDev.nvim` のコマンド体系には、2つのシンプルなルールがあります。

### 1. プレフィックスの置き換え (基本ルール)

**ほとんどのコマンド**は、元のプラグインのプレフィックス（`:UEP`, `:UBT` など）を `:UDEV` に置き換えるだけで、そのまま実行できます。

**例:**

  * `:UEP refresh` ➔ `:UDEV refresh`
  * `:UEP files` ➔ `:UDEV files`
  * `:UBT build` ➔ `:UDEV build`

  * `:USH start_sesstion` ➔ `:UDEV start_sesstion`

各機能の詳細については、サイドバーの各プラグインのページ（[UEP.nvim](UEP.nvim_ja)...）を参照してください。

### 2. 名前が変更されたコマンド (例外)

一部のコマンドは、他のプラグインとの機能衝突を避けたり、ラッパーとしてより分かりやすい名前を提供したりするために、**名前が変更されています**。

主に `UCM.nvim` のコマンドが対象です。

以下は、名前が変更されたコマンドの対応表です。

| 元のコマンド (Original Command) | 統一コマンド (Wrapper Command) |
| :--- | :--- |
| `:UCM new` | **`:UDEV new_class`** |
| `:UCM delete` | **`:UDEV delete_class`** |
| `:UCM rename` | **`:UDEV rename_class`** |
| `:UCM move` | **`:UDEV move_class`** |
| `:ULG start` | **`:UDEV start_log`** |
| `:ULG stop` | **`:UDEV stop_log`** |
| `:UEP system_open` | **`:UDEV system_open_file`** |
| `:UEP start` | **`:UDEV start_project`** |
| `:UEP stop` | **`:UDEV stop_project`** |
| `:UEA system_open` | **`:UDEV system_open_asset`** |
| `:UNX open` | **`:UDEV explorer_open`** |
| `:UNX close` | **`:UDEV explorer_close`** |
| `:UNX toggle` | **`:UDEV explorer_toggle`** |
| `:UNX refresh` | **`:UDEV explorer_refresh`** |

-----

> **Note:**
> `UnrealDev.nvim` を通さず、各プラグイン（`:UEP`, `:UBT` など）の元のコマンドを直接実行することも引き続き可能です。
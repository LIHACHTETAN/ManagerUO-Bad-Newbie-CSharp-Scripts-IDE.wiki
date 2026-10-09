# UO.OpenIDE

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

グラフィックエディタ Basic IDE を開きます。

## 正確な構文

```text
UO.OpenIDE() -> Unit
UO.OpenIDE(filePath:Any) -> Unit
```

## パラメーター

- `filePath` — オプションのパス。空白/空白 - ファイルを選択せず​​にエディタを開きます。相対は _manager.AutoloadPath から解決され、絶対は保持されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.OpenIDE は requested path を準備し、その後 Invoke は YokoScriptEditorGump.Open(_world,requested) を呼び出します。ファイルのスクリプトは、OpenIDE コマンドでは実行されません。
- エディタはグラフィカル ウィンドウであり、外部アプリケーション Launch ではありません。ファイルの読み取り/表示は、パスとエディター ロジックの存在に依存します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. OpenIDE

グラフィックエディタ Basic IDE を開きます。

Bridge.OpenIDE は requested path を準備し、その後 Invoke は YokoScriptEditorGump.Open(_world,requested) を呼び出します。ファイルのスクリプトは、OpenIDE コマンドでは実行されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `OpenIDE`.

#### 2. OpenIDE

Bridge.OpenIDE は requested path を準備し、その後 Invoke は YokoScriptEditorGump.Open(_world,requested) を呼び出します。ファイルのスクリプトは、OpenIDE コマンドでは実行されません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `OpenIDE`.

エディタはグラフィカル ウィンドウであり、外部アプリケーション Launch ではありません。ファイルの読み取り/表示は、パスとエディター ロジックの存在に依存します。


## 使用例

### 直接電話

```vb
# 直接電話
#
# グラフィックエディタ Basic IDE を開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # グラフィックエディタ Basic IDE を開きます。

    # グラフィックエディタ Basic IDE を開きます。
    UO.OpenIDE()
End Sub
```

**パラメーターと実行の説明:**

- グラフィックエディタ Basic IDE を開きます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# グラフィックエディタ Basic IDE を開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge.OpenIDE は requested path を準備し、その後 Invoke を呼び出します
    # YokoScriptEditorGump.Open(_world、requested)。ファイルのスクリプトは、OpenIDE コマンドでは実行されません。

    # Bridge.OpenIDE は requested path を準備し、その後 Invoke は YokoScriptEditorGump.Open(_world,requested) を呼び出します。ファイルのスクリプトは、OpenIDE コマンドでは実行されません。
    UO.OpenIDE("Example.bas")
End Sub
```

**パラメーターと実行の説明:**

- Bridge.OpenIDE は requested path を準備し、その後 Invoke は YokoScriptEditorGump.Open(_world,requested) を呼び出します。ファイルのスクリプトは、OpenIDE コマンドでは実行されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# グラフィックエディタ Basic IDE を開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # エディタはグラフィカル ウィンドウであり、外部アプリケーション Launch ではありません。ファイルの読み取り/表示は次のものに依存します
    # パスとエディター ロジックの存在。

    # エディタはグラフィカル ウィンドウであり、外部アプリケーション Launch ではありません。ファイルの読み取り/表示は、パスとエディター ロジックの存在に依存します。
    Dim path = "C:\UO Scripts\Example.bas"
    UO.OpenIDE(path)
End Sub
```

**パラメーターと実行の説明:**

- エディタはグラフィカル ウィンドウであり、外部アプリケーション Launch ではありません。ファイルの読み取り/表示は、パスとエディター ロジックの存在に依存します。

---

[ru](API-UO-OpenIDE) · [en](API-UO-OpenIDE-en) · [uk](API-UO-OpenIDE-uk) · [de](API-UO-OpenIDE-de) · [fr](API-UO-OpenIDE-fr) · [it](API-UO-OpenIDE-it) · [es](API-UO-OpenIDE-es) · [zh-tw](API-UO-OpenIDE-zh-tw) · [ja](API-UO-OpenIDE-ja) · [ko](API-UO-OpenIDE-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.Help

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Basic IDE に関するローカル ヒントを表示します。

## 正確な構文

```text
UO.Help() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は、UO.*、設定されたチャット プレフィックス、および SystemMessage 経由の Options > Basic IDE > Manual に関する行を出力します。ヘルプ リクエストはサーバーに送信されません。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

Basic IDE に関するローカル ヒントを表示します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# Basic IDE に関するローカル ヒントを表示します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Basic IDE に関するローカル ヒントを表示します。

    # Basic IDE に関するローカル ヒントを表示します。
    UO.Help()
End Sub
```

**パラメーターと実行の説明:**

- Basic IDE に関するローカル ヒントを表示します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# Basic IDE に関するローカル ヒントを表示します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は、UO.*、設定されたチャット プレフィックス、および Options > Basic に関する行を出力します。
    # IDE > Manual 経由 SystemMessage。ヘルプ リクエストはサーバーに送信されません。

    # ExecuteLegacyManualAlias は、UO.*、設定されたチャット プレフィックス、および SystemMessage 経由の Options > Basic IDE > Manual に関する行を出力します。ヘルプ リクエストはサーバーに送信されません。
    UO.Help()
    UO.OpenIDE()
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は、UO.*、設定されたチャット プレフィックス、および SystemMessage 経由の Options > Basic IDE > Manual に関する行を出力します。ヘルプ リクエストはサーバーに送信されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# Basic IDE に関するローカル ヒントを表示します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたローカル データのみを変更または表示します。サーバー確認はこちらから
    # チームはありません。

    # 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
    UO.Help()
    UO.Print("Options > Basic IDE > Manual")
End Sub
```

**パラメーターと実行の説明:**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

---

[ru](API-UO-Help) · [en](API-UO-Help-en) · [uk](API-UO-Help-uk) · [de](API-UO-Help-de) · [fr](API-UO-Help-fr) · [it](API-UO-Help-it) · [es](API-UO-Help-es) · [zh-tw](API-UO-Help-zh-tw) · [ja](API-UO-Help-ja) · [ko](API-UO-Help-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

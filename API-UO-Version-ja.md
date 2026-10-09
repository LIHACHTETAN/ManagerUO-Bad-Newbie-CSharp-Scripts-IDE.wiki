# UO.Version

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

製品名とバージョン runtime を出力します。

## 正確な構文

```text
UO.Version() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は、SystemMessage を介して bridge.RuntimeProductName および bridge.RuntimeProductVersion を出力します。これはログ文字列であり、返されるバージョン番号ではありません。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

製品名とバージョン runtime を出力します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 製品名とバージョン runtime を出力します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 製品名とバージョン runtime を出力します。

    # 製品名とバージョン runtime を出力します。
    UO.Version()
End Sub
```

**パラメーターと実行の説明:**

- 製品名とバージョン runtime を出力します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 製品名とバージョン runtime を出力します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は bridge.RuntimeProductName および bridge.RuntimeProductVersion を出力します
    # SystemMessage経由。これはログ文字列であり、返されるバージョン番号ではありません。

    # ExecuteLegacyManualAlias は、SystemMessage を介して bridge.RuntimeProductName および bridge.RuntimeProductVersion を出力します。これはログ文字列であり、返されるバージョン番号ではありません。
    UO.Version()
    UO.Help()
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は、SystemMessage を介して bridge.RuntimeProductName および bridge.RuntimeProductVersion を出力します。これはログ文字列であり、返されるバージョン番号ではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 製品名とバージョン runtime を出力します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたローカル データのみを変更または表示します。サーバー確認はこちらから
    # チームはありません。

    # 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
    UO.Version()
    UO.Print(UO.GetUserCodepage())
End Sub
```

**パラメーターと実行の説明:**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

---

[ru](API-UO-Version) · [en](API-UO-Version-en) · [uk](API-UO-Version-uk) · [de](API-UO-Version-de) · [fr](API-UO-Version-fr) · [it](API-UO-Version-it) · [es](API-UO-Version-es) · [zh-tw](API-UO-Version-zh-tw) · [ja](API-UO-Version-ja) · [ko](API-UO-Version-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

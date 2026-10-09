# UO.ShowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカルクライアントのログウィンドウを開きます。

## 正確な構文

```text
UO.ShowJournal() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ShowJournal は GameActions.OpenJournal(_world) を呼び出します。レコードはクリアされず、テキストはサーバーに送信されません。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ローカルクライアントのログウィンドウを開きます。

ShowJournal は GameActions.OpenJournal(_world) を呼び出します。レコードはクリアされず、テキストはサーバーに送信されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ShowJournal

ShowJournal は GameActions.OpenJournal(_world) を呼び出します。レコードはクリアされず、テキストはサーバーに送信されません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ShowJournal`.

指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ローカルクライアントのログウィンドウを開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ローカルクライアントのログウィンドウを開きます。

    # ローカルクライアントのログウィンドウを開きます。
    UO.ShowJournal()
End Sub
```

**パラメーターと実行の説明:**

- ローカルクライアントのログウィンドウを開きます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ローカルクライアントのログウィンドウを開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ShowJournal は GameActions.OpenJournal(_world) を呼び出します。レコードはクリアされず、テキストはサーバーに送信されません
    # が送信されます。

    # ShowJournal は GameActions.OpenJournal(_world) を呼び出します。レコードはクリアされず、テキストはサーバーに送信されません。
    UO.Print("Journal example")
    UO.ShowJournal()
End Sub
```

**パラメーターと実行の説明:**

- ShowJournal は GameActions.OpenJournal(_world) を呼び出します。レコードはクリアされず、テキストはサーバーに送信されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ローカルクライアントのログウィンドウを開きます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたローカル データのみを変更または表示します。サーバー確認はこちらから
    # チームはありません。

    # 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
    UO.ShowJournal()
    UO.Print(UO.LineCount())
End Sub
```

**パラメーターと実行の説明:**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

---

[ru](API-UO-ShowJournal) · [en](API-UO-ShowJournal-en) · [uk](API-UO-ShowJournal-uk) · [de](API-UO-ShowJournal-de) · [fr](API-UO-ShowJournal-fr) · [it](API-UO-ShowJournal-it) · [es](API-UO-ShowJournal-es) · [zh-tw](API-UO-ShowJournal-zh-tw) · [ja](API-UO-ShowJournal-ja) · [ko](API-UO-ShowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

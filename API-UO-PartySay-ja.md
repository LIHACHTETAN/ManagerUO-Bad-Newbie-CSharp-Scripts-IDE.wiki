# UO.PartySay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

グループ全体にメッセージを送信します。

## 正確な構文

```text
UO.PartySay(Msg:Any) -> Unit
```

## パラメーター

- `Msg` — ToString 経由でテキストメッセージを送信します。送信済みとして保存されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- GameActions.SayParty(text、0)を呼び出します。ゼロの serial はグループ メッセージを意味します。グループの構成と配信はサーバーによって決定されます。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

グループ全体にメッセージを送信します。

GameActions.SayParty(text、0)を呼び出します。ゼロの serial はグループ メッセージを意味します。グループの構成と配信はサーバーによって決定されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. PartySay

GameActions.SayParty(text、0)を呼び出します。ゼロの serial はグループ メッセージを意味します。グループの構成と配信はサーバーによって決定されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PartySay`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# グループ全体にメッセージを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # グループ全体にメッセージを送信します。

    # グループ全体にメッセージを送信します。
    UO.PartySay("Ready")
End Sub
```

**パラメーターと実行の説明:**

- グループ全体にメッセージを送信します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# グループ全体にメッセージを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # GameActions.SayParty(text、0)を呼び出します。ゼロの serial はグループ メッセージを意味します。構成
    # グループと配信はサーバーによって決定されます。

    # GameActions.SayParty(text、0)を呼び出します。ゼロの serial はグループ メッセージを意味します。グループの構成と配信はサーバーによって決定されます。
    Dim message = "Ready"
    If UO.IsOnline() Then
        UO.PartySay(message)
    End If
End Sub
```

**パラメーターと実行の説明:**

- GameActions.SayParty(text、0)を呼び出します。ゼロの serial はグループ メッセージを意味します。グループの構成と配信はサーバーによって決定されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# グループ全体にメッセージを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。組み込みの待機
    # 確認はありません。

    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。
    SendText("Ready")
End Sub

Sub SendText(message)
    # この例では、API ではなく、空の行をスキップします。
    If Len(message) > 0 Then
        UO.PartySay(message)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-PartySay) · [en](API-UO-PartySay-en) · [uk](API-UO-PartySay-uk) · [de](API-UO-PartySay-de) · [fr](API-UO-PartySay-fr) · [it](API-UO-PartySay-it) · [es](API-UO-PartySay-es) · [zh-tw](API-UO-PartySay-zh-tw) · [ja](API-UO-PartySay-ja) · [ko](API-UO-PartySay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.PartyPrivateMessageTo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

グループメンバーにプライベートメッセージを送信します。

## 正確な構文

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```

## パラメーター

- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `Msg` — ToString 経由でテキストメッセージを送信します。送信済みとして保存されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- PartySay は Text(1) および Arg(0) を受信します。 GameActions.SayParty(text, serial) は、送信された serial にメッセージをアドレス指定します。順序は最初に ObjID、次に Msg です。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

グループメンバーにプライベートメッセージを送信します。

PartySay は Text(1) および Arg(0) を受信します。 GameActions.SayParty(text, serial) は、送信された serial にメッセージをアドレス指定します。順序は最初に ObjID、次に Msg です。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. PartySay

PartySay は Text(1) および Arg(0) を受信します。 GameActions.SayParty(text, serial) は、送信された serial にメッセージをアドレス指定します。順序は最初に ObjID、次に Msg です。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PartySay`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# グループメンバーにプライベートメッセージを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # グループメンバーにプライベートメッセージを送信します。

    # グループメンバーにプライベートメッセージを送信します。
    UO.PartyPrivateMessageTo("lasttarget", "Ready")
End Sub
```

**パラメーターと実行の説明:**

- グループメンバーにプライベートメッセージを送信します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# グループメンバーにプライベートメッセージを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # PartySay は Text(1) および Arg(0) を受信します。 GameActions.SayParty(text, serial) はメッセージに対処します
    # serialによって送信されました。順序は最初に ObjID、次に Msg です。

    # PartySay は Text(1) および Arg(0) を受信します。 GameActions.SayParty(text, serial) は、送信された serial にメッセージをアドレス指定します。順序は最初に ObjID、次に Msg です。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.PartyPrivateMessageTo(id, "Ready")
    End If
End Sub
```

**パラメーターと実行の説明:**

- PartySay は Text(1) および Arg(0) を受信します。 GameActions.SayParty(text, serial) は、送信された serial にメッセージをアドレス指定します。順序は最初に ObjID、次に Msg です。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# グループメンバーにプライベートメッセージを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。組み込みの待機
    # 確認はありません。

    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。
    SendPartyMessage(UO.GetSerial("lasttarget"), "Ready")
End Sub

Sub SendPartyMessage(id, message)
    # ID は正しいグループ メンバーを参照する必要があります
    If id <> "0x00000000" And Len(message) > 0 Then
        UO.PartyPrivateMessageTo(id, message)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-PartyPrivateMessageTo) · [en](API-UO-PartyPrivateMessageTo-en) · [uk](API-UO-PartyPrivateMessageTo-uk) · [de](API-UO-PartyPrivateMessageTo-de) · [fr](API-UO-PartyPrivateMessageTo-fr) · [it](API-UO-PartyPrivateMessageTo-it) · [es](API-UO-PartyPrivateMessageTo-es) · [zh-tw](API-UO-PartyPrivateMessageTo-zh-tw) · [ja](API-UO-PartyPrivateMessageTo-ja) · [ko](API-UO-PartyPrivateMessageTo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.InviteToParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターをグループに参加させるための招待をリクエストします。

## 正確な構文

```text
UO.InviteToParty(ObjID:Any) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- PartyInvite は、serial を _manager.QueueTarget に通してから、RequestPartyInviteByTarget を呼び出します。まず、ターゲットのキューが準備され、その後、招待リクエストが送信されます。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

キャラクターをグループに参加させるための招待をリクエストします。

PartyInvite は、serial を _manager.QueueTarget に通してから、RequestPartyInviteByTarget を呼び出します。まず、ターゲットのキューが準備され、その後、招待リクエストが送信されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. PartyInvite

PartyInvite は、serial を _manager.QueueTarget に通してから、RequestPartyInviteByTarget を呼び出します。まず、ターゲットのキューが準備され、その後、招待リクエストが送信されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PartyInvite`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# キャラクターをグループに参加させるための招待をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # キャラクターをグループに参加させるための招待をリクエストします。

    # キャラクターをグループに参加させるための招待をリクエストします。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- キャラクターをグループに参加させるための招待をリクエストします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# キャラクターをグループに参加させるための招待をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # PartyInvite は、serial を _manager.QueueTarget に通してから呼び出します。
    # RequestPartyInviteByTarget。まずターゲットのキューが準備され、次にリクエストが送信されます
    # 招待状。

    # PartyInvite は、serial を _manager.QueueTarget に通してから、RequestPartyInviteByTarget を呼び出します。まず、ターゲットのキューが準備され、その後、招待リクエストが送信されます。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- PartyInvite は、serial を _manager.QueueTarget に通してから、RequestPartyInviteByTarget を呼び出します。まず、ターゲットのキューが準備され、その後、招待リクエストが送信されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# キャラクターをグループに参加させるための招待をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。組み込みの待機
    # 確認はありません。

    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists はローカル オブジェクトの読み込みのみをチェックします
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-InviteToParty) · [en](API-UO-InviteToParty-en) · [uk](API-UO-InviteToParty-uk) · [de](API-UO-InviteToParty-de) · [fr](API-UO-InviteToParty-fr) · [it](API-UO-InviteToParty-it) · [es](API-UO-InviteToParty-es) · [zh-tw](API-UO-InviteToParty-zh-tw) · [ja](API-UO-InviteToParty-ja) · [ko](API-UO-InviteToParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

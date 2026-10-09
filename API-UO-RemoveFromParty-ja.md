# UO.RemoveFromParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

serial によるグループ メンバーの削除を要求します。

## 正確な構文

```text
UO.RemoveFromParty(ObjID:Any) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- PartyRemove は RequestPartyRemoveMember を呼び出します。解決策は、現在のキャラクターとサーバーの役割によって異なります。参加者のリストは、このコマンドによって同期的に変更されません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

serial によるグループ メンバーの削除を要求します。

PartyRemove は RequestPartyRemoveMember を呼び出します。解決策は、現在のキャラクターとサーバーの役割によって異なります。参加者のリストは、このコマンドによって同期的に変更されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. PartyRemove

PartyRemove は RequestPartyRemoveMember を呼び出します。解決策は、現在のキャラクターとサーバーの役割によって異なります。参加者のリストは、このコマンドによって同期的に変更されません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PartyRemove`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# serial によるグループ メンバーの削除を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # serial によるグループ メンバーの削除を要求します。

    # serial によるグループ メンバーの削除を要求します。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- serial によるグループ メンバーの削除を要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# serial によるグループ メンバーの削除を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # PartyRemove は RequestPartyRemoveMember を呼び出します。解決策は現在のキャラクターの役割と
    # サーバー。参加者のリストは、このコマンドによって同期的に変更されません。

    # PartyRemove は RequestPartyRemoveMember を呼び出します。解決策は、現在のキャラクターとサーバーの役割によって異なります。参加者のリストは、このコマンドによって同期的に変更されません。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- PartyRemove は RequestPartyRemoveMember を呼び出します。解決策は、現在のキャラクターとサーバーの役割によって異なります。参加者のリストは、このコマンドによって同期的に変更されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# serial によるグループ メンバーの削除を要求します。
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
        UO.RemoveFromParty(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-RemoveFromParty) · [en](API-UO-RemoveFromParty-en) · [uk](API-UO-RemoveFromParty-uk) · [de](API-UO-RemoveFromParty-de) · [fr](API-UO-RemoveFromParty-fr) · [it](API-UO-RemoveFromParty-it) · [es](API-UO-RemoveFromParty-es) · [zh-tw](API-UO-RemoveFromParty-zh-tw) · [ja](API-UO-RemoveFromParty-ja) · [ko](API-UO-RemoveFromParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

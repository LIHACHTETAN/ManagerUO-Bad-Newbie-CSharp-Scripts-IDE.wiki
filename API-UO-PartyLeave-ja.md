# UO.PartyLeave

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のキャラクターにグループからの脱退を要求します。

## 正確な構文

```text
UO.PartyLeave() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Player が存在する場合に PartyLeave を実行すると、GameActions.RequestPartyQuit(_world.Player) が発生します。 Player がないと何も送信されません。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

現在のキャラクターにグループからの脱退を要求します。

Player が存在する場合に PartyLeave を実行すると、GameActions.RequestPartyQuit(_world.Player) が発生します。 Player がないと何も送信されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. PartyLeave

Player が存在する場合に PartyLeave を実行すると、GameActions.RequestPartyQuit(_world.Player) が発生します。 Player がないと何も送信されません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PartyLeave`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 現在のキャラクターにグループからの脱退を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 現在のキャラクターにグループからの脱退を要求します。

    # 現在のキャラクターにグループからの脱退を要求します。
    UO.PartyLeave()
End Sub
```

**パラメーターと実行の説明:**

- 現在のキャラクターにグループからの脱退を要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 現在のキャラクターにグループからの脱退を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Player が存在する場合に PartyLeave を実行すると、GameActions.RequestPartyQuit(_world.Player) が発生します。 Playerなし
    # 何も送信しません。

    # Player が存在する場合に PartyLeave を実行すると、GameActions.RequestPartyQuit(_world.Player) が発生します。 Player がないと何も送信されません。
    If UO.InParty() Then
        UO.PartyLeave()
    End If
End Sub
```

**パラメーターと実行の説明:**

- Player が存在する場合に PartyLeave を実行すると、GameActions.RequestPartyQuit(_world.Player) が発生します。 Player がないと何も送信されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 現在のキャラクターにグループからの脱退を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.PartyLeave()
    UO.Wait(500)
    UO.Print(UO.InParty())
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-PartyLeave) · [en](API-UO-PartyLeave-en) · [uk](API-UO-PartyLeave-uk) · [de](API-UO-PartyLeave-de) · [fr](API-UO-PartyLeave-fr) · [it](API-UO-PartyLeave-it) · [es](API-UO-PartyLeave-es) · [zh-tw](API-UO-PartyLeave-zh-tw) · [ja](API-UO-PartyLeave-ja) · [ko](API-UO-PartyLeave-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.PartyDeclineInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

保存されたグループへの招待を拒否します。

## 正確な構文

```text
UO.PartyDeclineInvite() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- PartyDeclineInvite Party.Inviter がゼロ以外の場合、Send_PartyDecline を送信し、Inviter をクリアします。招待がなければアクションはありません。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

保存されたグループへの招待を拒否します。

PartyDeclineInvite Party.Inviter がゼロ以外の場合、Send_PartyDecline を送信し、Inviter をクリアします。招待がなければアクションはありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. PartyDeclineInvite

PartyDeclineInvite Party.Inviter がゼロ以外の場合、Send_PartyDecline を送信し、Inviter をクリアします。招待がなければアクションはありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PartyDeclineInvite`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 保存されたグループへの招待を拒否します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 保存されたグループへの招待を拒否します。

    # 保存されたグループへの招待を拒否します。
    UO.PartyDeclineInvite()
End Sub
```

**パラメーターと実行の説明:**

- 保存されたグループへの招待を拒否します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 保存されたグループへの招待を拒否します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # PartyDeclineInvite Party.Inviter がゼロ以外の場合、Send_PartyDecline を送信し、Inviter をクリアします。
    # 招待がなければアクションはありません。

    # PartyDeclineInvite Party.Inviter がゼロ以外の場合、Send_PartyDecline を送信し、Inviter をクリアします。招待がなければアクションはありません。
    UO.PartyDeclineInvite()
    UO.Print(UO.InParty())
End Sub
```

**パラメーターと実行の説明:**

- PartyDeclineInvite Party.Inviter がゼロ以外の場合、Send_PartyDecline を送信し、Inviter をクリアします。招待がなければアクションはありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 保存されたグループへの招待を拒否します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.PartyDeclineInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-PartyDeclineInvite) · [en](API-UO-PartyDeclineInvite-en) · [uk](API-UO-PartyDeclineInvite-uk) · [de](API-UO-PartyDeclineInvite-de) · [fr](API-UO-PartyDeclineInvite-fr) · [it](API-UO-PartyDeclineInvite-it) · [es](API-UO-PartyDeclineInvite-es) · [zh-tw](API-UO-PartyDeclineInvite-zh-tw) · [ja](API-UO-PartyDeclineInvite-ja) · [ko](API-UO-PartyDeclineInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.PartyAcceptInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

保存されたグループへの招待を受け入れます。

## 正確な構文

```text
UO.PartyAcceptInvite() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- PartyAcceptInvite Party.Inviter がゼロ以外の場合、RequestPartyAccept を送信し、ローカルで Leader=Inviter を割り当て、Inviter をクリアします。招待がなければアクションはありません。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

保存されたグループへの招待を受け入れます。

PartyAcceptInvite Party.Inviter がゼロ以外の場合、RequestPartyAccept を送信し、ローカルで Leader=Inviter を割り当て、Inviter をクリアします。招待がなければアクションはありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. PartyAcceptInvite

PartyAcceptInvite Party.Inviter がゼロ以外の場合、RequestPartyAccept を送信し、ローカルで Leader=Inviter を割り当て、Inviter をクリアします。招待がなければアクションはありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PartyAcceptInvite`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 保存されたグループへの招待を受け入れます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 保存されたグループへの招待を受け入れます。

    # 保存されたグループへの招待を受け入れます。
    UO.PartyAcceptInvite()
End Sub
```

**パラメーターと実行の説明:**

- 保存されたグループへの招待を受け入れます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 保存されたグループへの招待を受け入れます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # PartyAcceptInvite Party.Inviter がゼロ以外の場合、ローカルで RequestPartyAccept を送信します
    # Leader=Inviterを割り当て、Inviterをクリアします。招待がなければアクションはありません。

    # PartyAcceptInvite Party.Inviter がゼロ以外の場合、RequestPartyAccept を送信し、ローカルで Leader=Inviter を割り当て、Inviter をクリアします。招待がなければアクションはありません。
    UO.PartyAcceptInvite()
    UO.Print(UO.InParty())
End Sub
```

**パラメーターと実行の説明:**

- PartyAcceptInvite Party.Inviter がゼロ以外の場合、RequestPartyAccept を送信し、ローカルで Leader=Inviter を割り当て、Inviter をクリアします。招待がなければアクションはありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 保存されたグループへの招待を受け入れます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.PartyAcceptInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-PartyAcceptInvite) · [en](API-UO-PartyAcceptInvite-en) · [uk](API-UO-PartyAcceptInvite-uk) · [de](API-UO-PartyAcceptInvite-de) · [fr](API-UO-PartyAcceptInvite-fr) · [it](API-UO-PartyAcceptInvite-it) · [es](API-UO-PartyAcceptInvite-es) · [zh-tw](API-UO-PartyAcceptInvite-zh-tw) · [ja](API-UO-PartyAcceptInvite-ja) · [ko](API-UO-PartyAcceptInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.QuestRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバータスクメニューを要求します。

## 正確な構文

```text
UO.QuestRequest() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- QuestRequest は GameActions.RequestQuestMenu(_world) をゲーム ストリームに送信します。チームはタスクを読んだり作成したりしません。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

サーバータスクメニューを要求します。

QuestRequest は GameActions.RequestQuestMenu(_world) をゲーム ストリームに送信します。チームはタスクを読んだり作成したりしません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. QuestRequest

QuestRequest は GameActions.RequestQuestMenu(_world) をゲーム ストリームに送信します。チームはタスクを読んだり作成したりしません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `QuestRequest`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# サーバータスクメニューを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # サーバータスクメニューを要求します。

    # サーバータスクメニューを要求します。
    UO.QuestRequest()
End Sub
```

**パラメーターと実行の説明:**

- サーバータスクメニューを要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# サーバータスクメニューを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # QuestRequest は GameActions.RequestQuestMenu(_world) をゲーム ストリームに送信します。チームは本を読まない
    # タスクは作成されません。

    # QuestRequest は GameActions.RequestQuestMenu(_world) をゲーム ストリームに送信します。チームはタスクを読んだり作成したりしません。
    If UO.IsOnline() Then
        UO.QuestRequest()
    End If
End Sub
```

**パラメーターと実行の説明:**

- QuestRequest は GameActions.RequestQuestMenu(_world) をゲーム ストリームに送信します。チームはタスクを読んだり作成したりしません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# サーバータスクメニューを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.QuestRequest()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-QuestRequest) · [en](API-UO-QuestRequest-en) · [uk](API-UO-QuestRequest-uk) · [de](API-UO-QuestRequest-de) · [fr](API-UO-QuestRequest-fr) · [it](API-UO-QuestRequest-it) · [es](API-UO-QuestRequest-es) · [zh-tw](API-UO-QuestRequest-zh-tw) · [ja](API-UO-QuestRequest-ja) · [ko](API-UO-QuestRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

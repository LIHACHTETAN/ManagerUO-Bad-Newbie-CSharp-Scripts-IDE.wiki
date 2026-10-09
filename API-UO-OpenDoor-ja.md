# UO.OpenDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターにドアを開けるよう要求します。

## 正確な構文

```text
UO.OpenDoor() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- OpenDoor は、Invoke 経由で GameActions.OpenDoor を呼び出します。 Serial ドアは受け入れられません。検索ルールと開くルールは GameActions/server に属します。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

キャラクターにドアを開けるよう要求します。

OpenDoor は、Invoke 経由で GameActions.OpenDoor を呼び出します。 Serial ドアは受け入れられません。検索ルールと開くルールは GameActions/server に属します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. OpenDoor

OpenDoor は、Invoke 経由で GameActions.OpenDoor を呼び出します。 Serial ドアは受け入れられません。検索ルールと開くルールは GameActions/server に属します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `OpenDoor`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# キャラクターにドアを開けるよう要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # キャラクターにドアを開けるよう要求します。

    # キャラクターにドアを開けるよう要求します。
    UO.OpenDoor()
End Sub
```

**パラメーターと実行の説明:**

- キャラクターにドアを開けるよう要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# キャラクターにドアを開けるよう要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # OpenDoor は、Invoke 経由で GameActions.OpenDoor を呼び出します。 Serial ドアは受け入れられません。検索して
    # 開始ルールは GameActions/server に属します。

    # OpenDoor は、Invoke 経由で GameActions.OpenDoor を呼び出します。 Serial ドアは受け入れられません。検索ルールと開くルールは GameActions/server に属します。
    If UO.IsOnline() Then
        UO.OpenDoor()
    End If
End Sub
```

**パラメーターと実行の説明:**

- OpenDoor は、Invoke 経由で GameActions.OpenDoor を呼び出します。 Serial ドアは受け入れられません。検索ルールと開くルールは GameActions/server に属します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# キャラクターにドアを開けるよう要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.OpenDoor()
    UO.Wait(250)
    UO.Print("Door request sent")
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-OpenDoor) · [en](API-UO-OpenDoor-en) · [uk](API-UO-OpenDoor-uk) · [de](API-UO-OpenDoor-de) · [fr](API-UO-OpenDoor-fr) · [it](API-UO-OpenDoor-it) · [es](API-UO-OpenDoor-es) · [zh-tw](API-UO-OpenDoor-zh-tw) · [ja](API-UO-OpenDoor-ja) · [ko](API-UO-OpenDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

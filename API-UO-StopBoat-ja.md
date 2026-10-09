# UO.StopBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ボートに動きを止めるよう要求します。

## 正確な構文

```text
UO.StopBoat() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- StopBoat は、方向 Player.Direction (または Player のない North) および speed=0 で BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ボートに動きを止めるよう要求します。

StopBoat は、方向 Player.Direction (または Player のない North) および speed=0 で BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. StopBoat

StopBoat は、方向 Player.Direction (または Player のない North) および speed=0 で BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `StopBoat`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ボートに動きを止めるよう要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ボートに動きを止めるよう要求します。

    # ボートに動きを止めるよう要求します。
    UO.StopBoat()
End Sub
```

**パラメーターと実行の説明:**

- ボートに動きを止めるよう要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ボートに動きを止めるよう要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # StopBoat は、方向 Player.Direction (または方向を指定しない North) で BoatMovingManager.MoveRequest を呼び出します。
    # Player) および speed=0。このリクエストはボートのサーバー位置を返しません。

    # StopBoat は、方向 Player.Direction (または Player のない North) および speed=0 で BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。
    If UO.IsOnline() Then
        UO.StopBoat()
    End If
End Sub
```

**パラメーターと実行の説明:**

- StopBoat は、方向 Player.Direction (または Player のない North) および speed=0 で BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ボートに動きを止めるよう要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.StopBoat()
    UO.Wait(250)
    UO.Print(UO.GetX())
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-StopBoat) · [en](API-UO-StopBoat-en) · [uk](API-UO-StopBoat-uk) · [de](API-UO-StopBoat-de) · [fr](API-UO-StopBoat-fr) · [it](API-UO-StopBoat-it) · [es](API-UO-StopBoat-es) · [zh-tw](API-UO-StopBoat-zh-tw) · [ja](API-UO-StopBoat-ja) · [ko](API-UO-StopBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

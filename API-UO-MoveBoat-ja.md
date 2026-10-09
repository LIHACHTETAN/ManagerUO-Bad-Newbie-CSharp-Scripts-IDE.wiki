# UO.MoveBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ボートの方向と速度を要求します。

## 正確な構文

```text
UO.MoveBoat(Direction:Any, Speed:Any) -> Unit
```

## パラメーター

- `Direction` — Integer、下位 3 ビットは方向 0..7 を設定します: N、NE、E、SE、S、SW、W、NW。
- `Speed` — Integer、0..255 に限定され、byte に削減されます。 0 - stop request. Protocol code, not speed in cells/second.

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.MoveBoat は BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)) を呼び出します。現在のボートおよび制御権はクライアント/サーバーによって決定されます。
- Pathfinder に沿ってキャラクターを移動させず、ステップを待機せず、ボートの座標を返しません。 The server may reject the request.

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ボートの方向と速度を要求します。

Bridge.MoveBoat は BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)) を呼び出します。現在のボートおよび制御権はクライアント/サーバーによって決定されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. MoveBoat

Bridge.MoveBoat は BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)) を呼び出します。現在のボートおよび制御権はクライアント/サーバーによって決定されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `MoveBoat`.

Pathfinder に沿ってキャラクターを移動させず、ステップを待機せず、ボートの座標を返しません。 The server may reject the request.


## 使用例

### 直接電話

```vb
# 直接電話
#
# ボートの方向と速度を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ボートの方向と速度を要求します。

    # ボートの方向と速度を要求します。
    UO.MoveBoat(0, 1)
End Sub
```

**パラメーターと実行の説明:**

- ボートの方向と速度を要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ボートの方向と速度を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge.MoveBoat は BoatMovingManager.MoveRequest((Direction)(direction&7) を呼び出します、
    # clamp(speed,0,255)).現在のボートおよび制御権はクライアント/サーバーによって決定されます。

    # Bridge.MoveBoat は BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)) を呼び出します。現在のボートおよび制御権はクライアント/サーバーによって決定されます。
    UO.MoveBoat(2, 1)
    UO.Wait(500)
    UO.StopBoat()
End Sub
```

**パラメーターと実行の説明:**

- Bridge.MoveBoat は BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)) を呼び出します。現在のボートおよび制御権はクライアント/サーバーによって決定されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ボートの方向と速度を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Pathfinder に沿ってキャラクターを移動させず、ステップを待機せず、ボートの座標を返しません。サーバー
    # リクエストを拒否する場合があります。

    # Pathfinder に沿ってキャラクターを移動させず、ステップを待機せず、ボートの座標を返しません。 The server may reject the request.
    UO.MoveBoat(0, 0)
End Sub
```

**パラメーターと実行の説明:**

- Pathfinder に沿ってキャラクターを移動させず、ステップを待機せず、ボートの座標を返しません。 The server may reject the request.

---

[ru](API-UO-MoveBoat) · [en](API-UO-MoveBoat-en) · [uk](API-UO-MoveBoat-uk) · [de](API-UO-MoveBoat-de) · [fr](API-UO-MoveBoat-fr) · [it](API-UO-MoveBoat-it) · [es](API-UO-MoveBoat-es) · [zh-tw](API-UO-MoveBoat-zh-tw) · [ja](API-UO-MoveBoat-ja) · [ko](API-UO-MoveBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.MoveBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

詢問船的方向和速度。

## 完整語法

```text
UO.MoveBoat(Direction:Any, Speed:Any) -> Unit
```

## 參數

- `Direction` — Integer, 初級 3 位元設定方向 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` — Integer，限於0..255並減少為byte；0－停止請求。協定代碼，而不是單元/秒的速度。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.MoveBoat 呼叫 BoatMovingManager.MoveRequest((Direction)(direction&7)、clamp(speed,0,255))。目前的船隻和控制權由客戶端/伺服器決定。
- 不沿著 Pathfinder 移動角色，不等待一步，也不回到船的座標。伺服器可能會拒絕該請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

詢問船的方向和速度。

Bridge.MoveBoat 呼叫 BoatMovingManager.MoveRequest((Direction)(direction&7)、clamp(speed,0,255))。目前的船隻和控制權由客戶端/伺服器決定。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. MoveBoat

Bridge.MoveBoat 呼叫 BoatMovingManager.MoveRequest((Direction)(direction&7)、clamp(speed,0,255))。目前的船隻和控制權由客戶端/伺服器決定。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `MoveBoat`.

不沿著 Pathfinder 移動角色，不等待一步，也不回到船的座標。伺服器可能會拒絕該請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 詢問船的方向和速度。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 詢問船的方向和速度。

    # 詢問船的方向和速度。
    UO.MoveBoat(0, 1)
End Sub
```

**參數與執行說明:**

- 詢問船的方向和速度。

### 顯式選項

```vb
# 顯式選項
#
# 詢問船的方向和速度。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge.MoveBoat 呼叫 BoatMovingManager.MoveRequest((Direction)(direction&7),
    # clamp(speed,0,255))。目前的船隻和控制權由客戶端/伺服器決定。

    # Bridge.MoveBoat 呼叫 BoatMovingManager.MoveRequest((Direction)(direction&7)、clamp(speed,0,255))。目前的船隻和控制權由客戶端/伺服器決定。
    UO.MoveBoat(2, 1)
    UO.Wait(500)
    UO.StopBoat()
End Sub
```

**參數與執行說明:**

- Bridge.MoveBoat 呼叫 BoatMovingManager.MoveRequest((Direction)(direction&7)、clamp(speed,0,255))。目前的船隻和控制權由客戶端/伺服器決定。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 詢問船的方向和速度。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 不沿著 Pathfinder 移動角色，不等待一步，也不回到船的座標。伺服器
    # 可以拒絕該請求。

    # 不沿著 Pathfinder 移動角色，不等待一步，也不回到船的座標。伺服器可能會拒絕該請求。
    UO.MoveBoat(0, 0)
End Sub
```

**參數與執行說明:**

- 不沿著 Pathfinder 移動角色，不等待一步，也不回到船的座標。伺服器可能會拒絕該請求。

---

[ru](API-UO-MoveBoat) · [en](API-UO-MoveBoat-en) · [uk](API-UO-MoveBoat-uk) · [de](API-UO-MoveBoat-de) · [fr](API-UO-MoveBoat-fr) · [it](API-UO-MoveBoat-it) · [es](API-UO-MoveBoat-es) · [zh-tw](API-UO-MoveBoat-zh-tw) · [ja](API-UO-MoveBoat-ja) · [ko](API-UO-MoveBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

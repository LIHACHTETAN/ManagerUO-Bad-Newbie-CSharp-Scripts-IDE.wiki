# UO.InfoTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

顯示有關目前地圖的陸地/靜態物件的資訊。

## 完整語法

```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

## 參數

- `x` — 世界座標X。在單一參數形式中，Y 取自字元。
- `y` — 世界座標Y。兩個參數指定 X/Y；此指令沒有Z或map參數。

## 傳回值

Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

## 行為

- 不帶參數的互動式命令開啟了地面/靜態的範圍；項目或角色選擇被拒絕。所選圖塊顯示在視窗和日誌中。
- 不含參數的正規腳本讀取 X/Y 不帶範圍的字元。座標形狀專門針對指定單元格的地面 (Land)：它們不會選擇 Z 處的靜態圖層。
- 在命令模式下，找到的土地也會顯示在視窗中。在正常的腳本中，訊息會輸出到日誌中。若要讀取陣列中的靜態記錄，請使用 GetStaticTileData/GetWorldCell。
- 必須載入地圖。如果沒有土地，則不會傳回物件 - 將顯示一則訊息。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

顯示有關目前地圖的陸地/靜態物件的資訊。

報名表：
```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

不帶參數的互動式命令開啟了地面/靜態的範圍；項目或角色選擇被拒絕。所選圖塊顯示在視窗和日誌中。

測試片段C#：
```csharp
case "infotile":
                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)
                        break;
                    SystemMessage(bridge.GetTileInfoText(
                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),
                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),
                        bridge.WorldNumber));
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveTileInfoTarget

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

不含參數的正規腳本讀取 X/Y 不含範圍的字元。座標形式專門針對指定單元格的地面 (Land)：它們不會選擇 Z 處的靜態圖層。

測試片段C#：
```csharp
public int RequestInteractiveTileInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected != null && selected is not Entity;
                    string result = valid
                        ? FormatTileInfo(selected, _world.MapIndex)
                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Tile Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");
                return 1;
            });
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequestInteractiveTileInfoTarget`.

#### 3. GetTileInfoText

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

在命令模式下，找到的土地也會顯示在視窗中。在正常的腳本中，訊息會輸出到日誌中。若要讀取陣列中的靜態記錄，請使用 GetStaticTileData/GetWorldCell。

測試片段C#：
```csharp
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.";

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land)
                {
                    string result = FormatTileInfo(tile, map);
                    OpenInteractiveInfoGump("Basic Tile Information", result);
                    return result;
                }
            }
            return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.";
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetTileInfoText`.

#### 4. GetX

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

必須載入地圖。如果沒有土地，則不會傳回物件 - 將顯示一則訊息。

測試片段C#：
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetX`.

#### 5. GetY

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

必須載入地圖。如果沒有土地，則不會傳回物件 - 將顯示一則訊息。

測試片段C#：
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetY`.

Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。


## 範例

### 角色下方的地面

```vb
# 角色下方的地面
#
# 顯示有關目前地圖的陸地/靜態物件的資訊。
#
# Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、
# 數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

SUB Main()
    # 沒有爭論；程式中的X/Y均取自字元。
    # 這是訊息輸出，不是Array或層數。

    UO.InfoTile()
END SUB
```

**參數與執行說明:**

- 沒有爭論；程式中的X/Y均取自字元。
- 這是訊息輸出，不是Array或層數。

### 指定小區

```vb
# 指定小區
#
# 顯示有關目前地圖的陸地/靜態物件的資訊。
#
# Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、
# 數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

SUB Main()
    # x=1445, y=1690 — 目前卡片的儲存格。
    # 該命令描述了該單元的接地；對於靜態對象，您需要互動式選擇
    # API 讀取靜態。

    UO.InfoTile(1445, 1690)
END SUB
```

**參數與執行說明:**

- x=1445, y=1690 — 目前卡片的儲存格。
- 該命令描述了該單元的接地；對於靜態對象，您需要互動式選擇或 API 讀取靜態資料。

### 沿 X 的相鄰單元格

```vb
# 沿 X 的相鄰單元格
#
# 顯示有關目前地圖的陸地/靜態物件的資訊。
#
# Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、
# 數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

SUB Main()
    # 僅傳輸了 x；Y 保留角色的座標。
    # 高度和 map 未指定為參數。

    VAR x = UO.GetX() + 1
    UO.InfoTile(x)
END SUB
```

**參數與執行說明:**

- 僅傳輸了 x；Y 保留角色的座標。
- 高度和 map 未指定為參數。

---

[ru](API-UO-InfoTile) · [en](API-UO-InfoTile-en) · [uk](API-UO-InfoTile-uk) · [de](API-UO-InfoTile-de) · [fr](API-UO-InfoTile-fr) · [it](API-UO-InfoTile-it) · [es](API-UO-InfoTile-es) · [zh-tw](API-UO-InfoTile-zh-tw) · [ja](API-UO-InfoTile-ja) · [ko](API-UO-InfoTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

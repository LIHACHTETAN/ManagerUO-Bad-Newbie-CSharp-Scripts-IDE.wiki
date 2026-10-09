# UO.GetLandTileData

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從 tiledata 讀取擴充陸地參考記錄。

## 完整語法

```text
UO.GetLandTileData(Tile:Any) -> Any
```

## 參數

- `Tile` — Graphic/type 記錄，而不是 serial 也不是儲存格內的索引。土地表由球隊名稱本身選擇。

## 傳回值

7 欄位中的 Array 為有效的 graphic。所有欄位 Integer，name (String) 除外：

- `[0] graphic` - graphic/type 記錄。
- `[1] flags` — 低階 32 標誌位。
- `[2] name` - 來自 tiledata (String) 的名稱。
- `[3] texId` - ID 地面紋理。
- `[4] wet` - 1（如果安裝了 wet），否則為 0。
- 若是 impassable，則為 `[5] impassable` - 1，否則為 0。
- `[6] noDiagonal` — 若是 noDiagonal，則為 1，否則為 0。

對於無效的 graphic，沒有引用屬性：傳回短數組 `[переданный graphic, 0, ""]`。在閱讀屬性之前檢查完整長度。這不是 Pascal record 或物件清單。

## 行為

- 該命令讀取 tiledata 並且不需要世界上具有此 graphic 的物品。標誌描述資源；結果不會取代完整的路由檢查。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

從 tiledata 讀取擴充陸地參考記錄。該命令讀取 tiledata 並且不需要世界上具有此 graphic 的物品。標誌描述資源；結果不會取代完整的路由檢查。

```csharp
case "getlandtiledata":
                    return BuildTileData(0, Arg(0));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. BuildTileData

`BuildTileData` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `BuildTileData`.

#### 3. BuildTileData

`BuildTileData` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `BuildTileData`.

#### 4. BuildTileData

`BuildTileData` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`GetTileFlags`、`GetTileDataName`、`GetTileDataProperties`。

```csharp
private InjectionValue BuildTileData(int group, int tileId)
        {
            // Preserve the old [graphic, flags] indexes and append richer data.
            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].
            // Static: [graphic, flags, name, weight, layer, count, animId, hue,
            //          lightIndex, height, wet, impassable, surface, foliage,
            //          door, wall, container].
            var values = new List<InjectionValue>
            {
                new InjectionValue(tileId),
                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),
                new InjectionValue(bridge.GetTileDataName(group, tileId))
            };
            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));
            return new InjectionValue(values.ToArray());
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `BuildTileData`.

#### 5. GetTileFlags

`GetTileFlags` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetTileFlags`.

#### 6. GetTileDataName

`GetTileDataName` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;
            return string.Empty;
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetTileDataName`.

#### 7. GetTileDataProperties

`GetTileDataProperties` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];
                return new[]
                {
                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,
                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,
                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0
                };
            }
            return Array.Empty<int>();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetTileDataProperties`.

外部命令的結果：來自 7 欄位的 Array 有效 graphic。所有欄位 Integer，name (String) 除外：

- `[0] graphic` - graphic/type 記錄。
- `[1] flags` — 低階 32 標誌位。
- `[2] name` - 來自 tiledata (String) 的名稱。
- `[3] texId` - ID 地面紋理。
- `[4] wet` - 1（如果安裝了 wet），否則為 0。
- 若是 impassable，則為 `[5] impassable` - 1，否則為 0。
- `[6] noDiagonal` — 若是 noDiagonal，則為 1，否則為 0。

對於無效的 graphic，沒有引用屬性：傳回短數組 `[переданный graphic, 0, ""]`。在閱讀屬性之前檢查完整長度。這不是 Pascal record 或物件清單。


## 範例

### 讀取條目名稱

```vb
# 讀取條目名稱
#
# 從 tiledata 讀取擴充陸地參考記錄。
#
# 7 欄位中的 Array 為有效的 graphic。所有欄位 Integer，name (String) 除外：
#
# - `[0] graphic` - graphic/type 記錄。
# - `[1] flags` — 低階 32 標誌位。
# - `[2] name` - 來自 tiledata (String) 的名稱。
# - `[3] texId` - ID 地面紋理。
# - `[4] wet` - 1（如果安裝了 wet），否則為 0。
# - 若是 impassable，則為 `[5] impassable` - 1，否則為 0。
# - `[6] noDiagonal` — 若是 noDiagonal，則為 1，否則為 0。
#
# 對於無效的 graphic，沒有引用屬性：傳回短數組 `[переданный graphic, 0, ""]`。在閱讀屬性之前檢查完整長度。這不是 Pascal record
# 或物件清單。

SUB Main()
    # Tile — 所選表的數字 graphic。
    # data[2] 包含名稱。長度檢查將完整條目與無效 graphic 的短條目分開。

    # Tile — 所選表的數字 graphic。
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        UO.Print(data[2])
    ELSE
        UO.Print('Tiledata entry is unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- Tile — 所選表的數字 graphic。
- data[2] 包含名稱。長度檢查將完整條目與無效 graphic 的短條目分開。

### 檢查單一布林標誌

```vb
# 檢查單一布林標誌
#
# 從 tiledata 讀取擴充陸地參考記錄。
#
# 7 欄位中的 Array 為有效的 graphic。所有欄位 Integer，name (String) 除外：
#
# - `[0] graphic` - graphic/type 記錄。
# - `[1] flags` — 低階 32 標誌位。
# - `[2] name` - 來自 tiledata (String) 的名稱。
# - `[3] texId` - ID 地面紋理。
# - `[4] wet` - 1（如果安裝了 wet），否則為 0。
# - 若是 impassable，則為 `[5] impassable` - 1，否則為 0。
# - `[6] noDiagonal` — 若是 noDiagonal，則為 1，否則為 0。
#
# 對於無效的 graphic，沒有引用屬性：傳回短數組 `[переданный graphic, 0, ""]`。在閱讀屬性之前檢查完整長度。這不是 Pascal record
# 或物件清單。

SUB Main()
    # data[5] - 單獨欄位 impassable：1=true、0=false。
    # 此檢查不考慮單元格中的其他物件或角色的能力。

    # data[5] - 單獨欄位 impassable：1=true、0=false。
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        IF data[5] THEN
            UO.Print('Impassable flag is set')
        ELSE
            UO.Print('Impassable flag is not set')
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- data[5] - 單獨欄位 impassable：1=true、0=false。
- 此檢查不考慮單元格中的其他物件或角色的能力。

### 列印 graphic 和通用標誌掩碼

```vb
# 列印 graphic 和通用標誌掩碼
#
# 從 tiledata 讀取擴充陸地參考記錄。
#
# 7 欄位中的 Array 為有效的 graphic。所有欄位 Integer，name (String) 除外：
#
# - `[0] graphic` - graphic/type 記錄。
# - `[1] flags` — 低階 32 標誌位。
# - `[2] name` - 來自 tiledata (String) 的名稱。
# - `[3] texId` - ID 地面紋理。
# - `[4] wet` - 1（如果安裝了 wet），否則為 0。
# - 若是 impassable，則為 `[5] impassable` - 1，否則為 0。
# - `[6] noDiagonal` — 若是 noDiagonal，則為 1，否則為 0。
#
# 對於無效的 graphic，沒有引用屬性：傳回短數組 `[переданный graphic, 0, ""]`。在閱讀屬性之前檢查完整長度。這不是 Pascal record
# 或物件清單。

SUB Main()
    # data[0]重複發送的graphic，data[1]是通用標誌遮罩。
    # 遮罩可以同時包含多個位元；它的數值不是serial。

    # data[0]重複發送的graphic，data[1]是通用標誌遮罩。
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        UO.Print('Graphic: ' + CStr(data[0]))
        UO.Print('Flags: ' + CStr(data[1]))
    END IF
END SUB
```

**參數與執行說明:**

- data[0]重複發送的graphic，data[1]是通用標誌遮罩。
- 遮罩可以同時包含多個位元；它的數值不是serial。

---

[ru](API-UO-GetLandTileData) · [en](API-UO-GetLandTileData-en) · [uk](API-UO-GetLandTileData-uk) · [de](API-UO-GetLandTileData-de) · [fr](API-UO-GetLandTileData-fr) · [it](API-UO-GetLandTileData-it) · [es](API-UO-GetLandTileData-es) · [zh-tw](API-UO-GetLandTileData-zh-tw) · [ja](API-UO-GetLandTileData-ja) · [ko](API-UO-GetLandTileData-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

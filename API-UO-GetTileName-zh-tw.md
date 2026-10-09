# UO.GetTileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從條目 tiledata 中讀取名稱 graphic。

## 完整語法

```text
UO.GetTileName(group:Any, tileId:Any) -> String
```

## 參數

- `group` — 0——土地表（land）；1 - 靜態 graphic 表。此實作將任何非零 group 視為第二個表；使用0或1。
- `tileId` — Graphic/type記錄在tiledata中，通常為整數0…65535。這不是物件的 serial 或單元格內的靜態索引。

## 傳回值

String - 遊戲檔案 tiledata 中的名稱。空字串表示空名稱或無效的 tileId。名稱取自遊戲資源，不會自動翻譯為 IDE 介面語言。這不是伺服器中特定項目的名稱。

## 行為

- 此指令讀取graphic參考條目；不需要世界座標。即使 tileId 相同，group=0 和 group=1 選擇不同的表。
- 該屬性是從 graphic 資料中讀取的，而不是從特定項目的當前狀態讀取的。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetTileName

從條目 tiledata 中讀取名稱 graphic。此階段稱為`GetTileDataName`。此指令讀取graphic參考條目；不需要世界座標。即使 tileId 相同，group=0 和 group=1 選擇不同的表。此屬性是從 graphic 資料中讀取的，而不是從特定項目的目前狀態讀取的。

```csharp
public string GetTileName(InjectionValue group, InjectionValue tileId)
            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetTileName`.

#### 2. GetTileDataName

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

外部指令的結果：String - 遊戲檔案中的名稱 tiledata。空字串表示空名稱或無效的 tileId。名稱取自遊戲資源，不會自動翻譯為 IDE 介面語言。這不是伺服器中特定項目的名稱。


## 範例

### 讀出著名的static graphic的屬性

```vb
# 讀出著名的static graphic的屬性
#
# 從條目 tiledata 中讀取名稱 graphic。
#
# String - 遊戲檔案 tiledata 中的名稱。空字串表示空名稱或無效的 tileId。名稱取自遊戲資源，不會自動翻譯為 IDE 介面語言。這不是伺服器中特定項目的名稱。

SUB Main()
    # group=1 選擇static tiledata; tileId=0x0CCA - graphic 樹。
    # value 包含返回部分中所述的結果；其意義與serial不一致。

    # group=1 選擇static tiledata; tileId=0x0CCA - graphic 樹。
    VAR value = UO.GetTileName(1, 0x0CCA)
    IF value <> '' THEN
        UO.Print(value)
    ELSE
        UO.Print('No tiledata name')
    END IF
END SUB
```

**參數與執行說明:**

- group=1 選擇static tiledata; tileId=0x0CCA - graphic 樹。
- value 包含返回部分中所述的結果；其意義與serial不一致。

### 讀取找到的項目的 graphic 屬性

```vb
# 讀取找到的項目的 graphic 屬性
#
# 從條目 tiledata 中讀取名稱 graphic。
#
# String - 遊戲檔案 tiledata 中的名稱。空字串表示空名稱或無效的 tileId。名稱取自遊戲資源，不會自動翻譯為 IDE 介面語言。這不是伺服器中特定項目的名稱。

SUB Main()
    # FindType 返回 serial。 GetType 將其轉換為數位 graphic。
    # group=1 用於物品；在tileId中傳輸的是graphic，而不是item。

    # FindType 返回 serial。 GetType 將其轉換為數位 graphic。
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileName(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**參數與執行說明:**

- FindType 返回 serial。 GetType 將其轉換為數位 graphic。
- group=1 用於物品；在tileId中傳輸的是graphic，而不是item。

### 讀取角色下土地的屬性

```vb
# 讀取角色下土地的屬性
#
# 從條目 tiledata 中讀取名稱 graphic。
#
# String - 遊戲檔案 tiledata 中的名稱。空字串表示空名稱或無效的 tileId。名稱取自遊戲資源，不會自動翻譯為 IDE 介面語言。這不是伺服器中特定項目的名稱。

SUB Main()
    # 前兩個參數GetLandscapeTile是當前世界X/Y；第三個是目前地圖。
    # land[0] 包含 graphic 地。 group=0 選擇land tiledata。對於 GetTileLayer/GetTileHeight，接地為 0。

    # 前兩個參數GetLandscapeTile是當前世界X/Y；第三個是目前地圖。
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileName(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**參數與執行說明:**

- 前兩個參數GetLandscapeTile是當前世界X/Y；第三個是目前地圖。
- land[0] 包含 graphic 地。 group=0 選擇land tiledata。對於 GetTileLayer/GetTileHeight，接地為 0。

---

[ru](API-UO-GetTileName) · [en](API-UO-GetTileName-en) · [uk](API-UO-GetTileName-uk) · [de](API-UO-GetTileName-de) · [fr](API-UO-GetTileName-fr) · [it](API-UO-GetTileName-it) · [es](API-UO-GetTileName-es) · [zh-tw](API-UO-GetTileName-zh-tw) · [ja](API-UO-GetTileName-ja) · [ko](API-UO-GetTileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.GetSurfaceZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取單元格中地面的平均高度。

## 完整語法

```text
UO.GetSurfaceZ(X:Any, Y:Any, WorldNum:Any) -> Any
```

## 參數

- `X` — 目前地圖單元的世界座標X，而不是阿甘中的位置。
- `Y` — 目前地圖單元的世界座標Y。
- `WorldNum` — 卡/面號；使用 UO.WorldNum()。僅讀取目前載入的卡片。

## 傳回值

Integer - Land.AverageZ，包括負高度和0。如果沒有地圖/地面或地圖不匹配，則傳回 0，因此該值無法區分缺失資料和 0 的真實高度。這不是 Boolean，即最近靜態的地板或高度。

## 行為

- 此指令讀取本機地圖，不會觸發移動或target。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z、graphic/type的高度、hue的顏色、旗幟和裝備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。

### 內部函數：從呼叫到結果

這是一個真實的 C# 客戶端方法鏈。內部方法的名稱不是附加的 UO 指令。要運行的程式碼和所有支援過程如下所示。

#### 1. ExecuteClientApiCompatibility

GetSurfaceZ 分支接受 X/Y/WorldNum。

從同名的 bridge 方法返回 Integer。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetSurfaceZ

將讀取的內容傳送到遊戲串流，檢查目前卡片並透過Map.GetTile找到Land。

返回第一塊土地的AverageZ；當 0 資料不可用時。此處未選擇高度Item/Multi/Static。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetSurfaceZ`.

#### 3. GetChunk2

取得地圖塊的X/Y和load標誌。在計算線性索引之前檢查兩個軸；負且太大的座標給出 null。

傳回載入/重複使用的 Chunk 或 null。當load=true時可以從資源中讀取一個區塊；冷讀沒有嚴格的時間保證。

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

讀取不會移動字元或向伺服器發送命令。幾何形狀在請求之間發生變化；生成的數組是此讀取的結果，而不是對更改的訂閱。


## 範例

### 角色平均身高

```vb
# 角色平均身高
#
# 讀取單元格中地面的平均高度。
#
# Integer - Land.AverageZ，包括負高度和0。如果沒有地圖/地面或地圖不匹配，則傳回 0，因此該值無法區分缺失資料和 0 的真實高度。這不是
# Boolean，即最近靜態的地板或高度。

SUB Main()
    # 所有三個參數都與地圖的當前單元格相關。 z 是數字高度，不是移動的結果。

    # 所有三個參數都與地圖的當前單元格相關。 z 是數字高度，不是移動的結果。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR z = UO.GetSurfaceZ(x, y, map)
    UO.Print('Average land Z: ' + CStr(z))
END SUB
```

**參數與執行說明:**

- 所有三個參數都與地圖的當前單元格相關。 z 是數字高度，不是移動的結果。

### 閱讀前檢查土地供應情況

```vb
# 閱讀前檢查土地供應情況
#
# 讀取單元格中地面的平均高度。
#
# Integer - Land.AverageZ，包括負高度和0。如果沒有地圖/地面或地圖不匹配，則傳回 0，因此該值無法區分缺失資料和 0 的真實高度。這不是
# Boolean，即最近靜態的地板或高度。

SUB Main()
    # 需要 GetMapCell 來區分缺失資料和 0 的高度。地圖在兩次調用之間仍可能發生變化。

    # 需要 GetMapCell 來區分缺失資料和 0 的高度。地圖在兩次調用之間仍可能發生變化。
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Average: ' + CStr(UO.GetSurfaceZ(x, y, map)))
    ELSE
        UO.Print('No land data')
    END IF
END SUB
```

**參數與執行說明:**

- 需要 GetMapCell 來區分缺失資料和 0 的高度。地圖在兩次調用之間仍可能發生變化。

### 顯示向東平均高度的變化

```vb
# 顯示向東平均高度的變化
#
# 讀取單元格中地面的平均高度。
#
# Integer - Land.AverageZ，包括負高度和0。如果沒有地圖/地面或地圖不匹配，則傳回 0，因此該值無法區分缺失資料和 0 的真實高度。這不是
# Boolean，即最近靜態的地板或高度。

SUB Main()
    # 差異顯示了地球的坡度。此範例不移動任何東西，也不計算路線。

    # 差異顯示了地球的坡度。此範例不移動任何東西，也不計算路線。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR a = UO.GetMapCell(x, y, map)
    VAR b = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(a) = 3 AND GetArrayLength(b) = 3 THEN
        VAR difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map)
        UO.Print('Average difference: ' + CStr(difference))
    END IF
END SUB
```

**參數與執行說明:**

- 差異顯示了地球的坡度。此範例不移動任何東西，也不計算路線。

---

[ru](API-UO-GetSurfaceZ) · [en](API-UO-GetSurfaceZ-en) · [uk](API-UO-GetSurfaceZ-uk) · [de](API-UO-GetSurfaceZ-de) · [fr](API-UO-GetSurfaceZ-fr) · [it](API-UO-GetSurfaceZ-it) · [es](API-UO-GetSurfaceZ-es) · [zh-tw](API-UO-GetSurfaceZ-zh-tw) · [ja](API-UO-GetSurfaceZ-ja) · [ko](API-UO-GetSurfaceZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

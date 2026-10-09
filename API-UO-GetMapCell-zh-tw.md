# UO.GetMapCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在一個地圖單元格中讀取 graphic、高度和土地標誌。

## 完整語法

```text
UO.GetMapCell(X:Any, Y:Any, WorldNum:Any) -> Any
```

## 參數

- `X` — 目前地圖單元的世界座標X，而不是阿甘中的位置。
- `Y` — 目前地圖單元的世界座標Y。
- `WorldNum` — 卡/面號；使用 UO.WorldNum()。僅讀取目前載入的卡片。

## 傳回值

Array 三分之三 Integer: [0] graphic/type 土地， [1] 全球的 Z 理由 land, [2] 更年輕 32 標誌位 tiledata。無法存取的單元格或另一張卡給出了一個空的單元格 Array。這不是 serial, Boolean 或者 Pascal record;不要使用字段。Tile/.Z。對於字段數調用 GetArrayLength(cell).

## 行為

- 此指令讀取本機地圖，不會觸發移動或target。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z、graphic/type的高度、hue的顏色、旗幟和裝備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。

### 內部函數：從呼叫到結果

這是一個真實的 C# 客戶端方法鏈。內部方法的名稱不是附加的 UO 指令。要運行的程式碼和所有支援過程如下所示。

#### 1. ExecuteClientApiCompatibility

GetMapCell 分支採用三個參數 X/Y/WorldNum 並將它們轉換為 Integer。

將 int[] 從 bridge.GetLandscapeTile 複製到 Array 腳本值，保留所有三個欄位的順序。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLandscapeTile

透過遊戲串流上的 Invoke 接收 X/Y/卡。如果對映不匹配，則傳回空的int[]；否則在單元清單中尋找 Land。

返回 [graphic, Z, flags32] 或空數組。 Z是land的基數，flags32是tiledata的低位32。 GetSurfaceZ 單獨讀取 AverageZ。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLandscapeTile`.

#### 3. GetChunk2

取得地圖塊的X/Y和load標誌。在計算線性索引之前檢查兩個軸；負且太大的座標給出 null。

傳回載入/重複使用的 Chunk 或 null。當load=true時可以從資源中讀取一個區塊；冷讀沒有嚴格的時間保證。

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

讀取不會移動字元或向伺服器發送命令。幾何形狀在請求之間發生變化；生成的數組是此讀取的結果，而不是對更改的訂閱。


## 範例

### 閱讀角色下方的地面

```vb
# 閱讀角色下方的地面
#
# 在一個地圖單元格中讀取 graphic、高度和土地標誌。
#
# Array 三分之三 Integer: [0] graphic/type 土地， [1] 全球的 Z 理由 land, [2] 更年輕 32 標誌位
# tiledata。無法存取的單元格或另一張卡給出了一個空的單元格 Array。這不是 serial, Boolean 或者 Pascal
# record;不要使用字段。Tile/.Z。對於字段數調用 GetArrayLength(cell).

SUB Main()
    # X/Y取自self，WorldNum是目前卡。 cell 保存一次呼叫的所有欄位。
    # 索引以 0 開頭。 cell[1]是高度，並不是搜尋成功的標誌；在索引之前檢查空數組。

    # X/Y取自self，WorldNum是目前卡。 cell 保存一次呼叫的所有欄位。
    VAR cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Type: ' + CStr(cell[0]))
        UO.Print('Land Z: ' + CStr(cell[1]))
        UO.Print('Flags: ' + CStr(cell[2]))
    ELSE
        UO.Print('Map cell unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- X/Y取自self，WorldNum是目前卡。 cell 保存一次呼叫的所有欄位。
- 索引以 0 開頭。 cell[1]是高度，並不是搜尋成功的標誌；在索引之前檢查空數組。

### 比較兩個相鄰的單元格

```vb
# 比較兩個相鄰的單元格
#
# 在一個地圖單元格中讀取 graphic、高度和土地標誌。
#
# Array 三分之三 Integer: [0] graphic/type 土地， [1] 全球的 Z 理由 land, [2] 更年輕 32 標誌位
# tiledata。無法存取的單元格或另一張卡給出了一個空的單元格 Array。這不是 serial, Boolean 或者 Pascal
# record;不要使用字段。Tile/.Z。對於字段數調用 GetArrayLength(cell).

SUB Main()
    # 第二次呼叫讀取東邊的方塊，兩者都使用同一張卡。
    # 地面高度的差異並不能證明通過性：牆壁、靜力學和其他物體是單獨檢查的。

    # 第二次呼叫讀取東邊的方塊，兩者都使用同一張卡。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR here = UO.GetMapCell(x, y, map)
    VAR east = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(here) = 3 AND GetArrayLength(east) = 3 THEN
        UO.Print('Land difference: ' + CStr(east[1] - here[1]))
    END IF
END SUB
```

**參數與執行說明:**

- 第二次呼叫讀取東邊的方塊，兩者都使用同一張卡。
- 地面高度的差異並不能證明通過性：牆壁、靜力學和其他物體是單獨檢查的。

### 將地球底部與平均表面進行比較

```vb
# 將地球底部與平均表面進行比較
#
# 在一個地圖單元格中讀取 graphic、高度和土地標誌。
#
# Array 三分之三 Integer: [0] graphic/type 土地， [1] 全球的 Z 理由 land, [2] 更年輕 32 標誌位
# tiledata。無法存取的單元格或另一張卡給出了一個空的單元格 Array。這不是 serial, Boolean 或者 Pascal
# record;不要使用字段。Tile/.Z。對於字段數調用 GetArrayLength(cell).

SUB Main()
    # GetMapCell 讀作 Land.Z； GetSurfaceZ 讀取為 Land.AverageZ。
    # 兩個值都是高度。在傾斜的地面上，它們可能會有所不同；這不是房子地板的高度。

    # GetMapCell 讀作 Land.Z； GetSurfaceZ 讀取為 Land.AverageZ。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        VAR average = UO.GetSurfaceZ(x, y, map)
        UO.Print('Base: ' + CStr(cell[1]) + ', average: ' + CStr(average))
    END IF
END SUB
```

**參數與執行說明:**

- GetMapCell 讀作 Land.Z； GetSurfaceZ 讀取為 Land.AverageZ。
- 兩個值都是高度。在傾斜的地面上，它們可能會有所不同；這不是房子地板的高度。

---

[ru](API-UO-GetMapCell) · [en](API-UO-GetMapCell-en) · [uk](API-UO-GetMapCell-uk) · [de](API-UO-GetMapCell-de) · [fr](API-UO-GetMapCell-fr) · [it](API-UO-GetMapCell-it) · [es](API-UO-GetMapCell-es) · [zh-tw](API-UO-GetMapCell-zh-tw) · [ja](API-UO-GetMapCell-ja) · [ko](API-UO-GetMapCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

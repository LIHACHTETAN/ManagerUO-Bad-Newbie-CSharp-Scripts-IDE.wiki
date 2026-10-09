# UO.GetLayerCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

計算一個單元格中的非地球幾何記錄。

## 完整語法

```text
UO.GetLayerCount(X:Any, Y:Any, WorldNum:Any) -> Any
```

## 參數

- `X` — 目前地圖單元的世界座標X，而不是阿甘中的位置。
- `Y` — 目前地圖單元的世界座標Y。
- `WorldNum` — 卡/面號；使用 UO.WorldNum()。僅讀取目前載入的卡片。

## 傳回值

Integer — GetStaticTiles 收到的三元組 graphic/Z/hue 的數量。在目前客戶端中考慮了Static、Multi、Item：多個相同高度的記錄分別統計。空方格/另一張牌給 0。這不是設備層數，不是樓層數，不是唯一高度數，也不是Boolean。

## 行為

- 此指令讀取本機地圖，不會觸發移動或target。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z、graphic/type的高度、hue的顏色、旗幟和裝備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。
- 該組合對應於 ReadStaticsXY，而不是 GetLayer 或 ObjAtLayer。此客戶端包括動態物品和零件Multi；原參考書Stealth介紹了靜態計數器。

### 內部函數：從呼叫到結果

這是一個真實的 C# 客戶端方法鏈。內部方法的名稱不是附加的 UO 指令。要運行的程式碼和所有支援過程如下所示。

#### 1. ExecuteClientApiCompatibility

GetLayerCount 分支將 X/Y/WorldNum 傳遞到 GetStaticTiles。

將平面 int[] 的長度除以 3 並傳回 Integer。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

在遊戲執行緒上取得X/Y/map，然後透過Map.GetTile迭代單元格物件列表。

返回 Static、Multi 和 Item 的平三元組 graphic/Z/hue。這是目前客戶端的擴展：樣本包括房屋的負載部分和地面上的物品，但不包括 Land 和 Mobile。映射不匹配會導致空數組。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticTiles`.

#### 3. GetChunk2

取得地圖塊的X/Y和load標誌。在計算線性索引之前檢查兩個軸；負且太大的座標給出 null。

傳回載入/重複使用的 Chunk 或 null。當load=true時可以從資源中讀取一個區塊；冷讀沒有嚴格的時間保證。

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

讀取不會移動字元或向伺服器發送命令。幾何形狀在請求之間發生變化；生成的數組是此讀取的結果，而不是對更改的訂閱。


## 範例

### 統計字元下的記錄數

```vb
# 統計字元下的記錄數
#
# 計算一個單元格中的非地球幾何記錄。
#
# Integer — GetStaticTiles 收到的三元組 graphic/Z/hue
# 的數量。在目前客戶端中考慮了Static、Multi、Item：多個相同高度的記錄分別統計。空方格/另一張牌給 0。這不是設備層數，不是樓層數，不是唯一高度數，也不是Boolean。

SUB Main()
    # count — 單元記錄數； 1 意味著一次進入，而不是邏輯上的成功。

    # count — 單元記錄數； 1 意味著一次進入，而不是邏輯上的成功。
    VAR count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**參數與執行說明:**

- count — 單元記錄數； 1 意味著一次進入，而不是邏輯上的成功。

### 讀出三聯體並從一張圖片中數出

```vb
# 讀出三聯體並從一張圖片中數出
#
# 計算一個單元格中的非地球幾何記錄。
#
# Integer — GetStaticTiles 收到的三元組 graphic/Z/hue
# 的數量。在目前客戶端中考慮了Static、Multi、Item：多個相同高度的記錄分別統計。空方格/另一張牌給 0。這不是設備層數，不是樓層數，不是唯一高度數，也不是Boolean。

SUB Main()
    # ReadStaticsXY 返回平坦的 Array：graphic、Z、hue，然後是接下來的三個。
    # 將長度除以 3 即可統計快照的記錄數。如果世界發生了變化，單獨的 GetLayerCount 稍後可能會給出不同的數字。

    # ReadStaticsXY 返回平坦的 Array：graphic、Z、hue，然後是接下來的三個。
    VAR tiles = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = CInt(GetArrayLength(tiles) / 3)
    UO.Print('Records in this snapshot: ' + CStr(count))
END SUB
```

**參數與執行說明:**

- ReadStaticsXY 返回平坦的 Array：graphic、Z、hue，然後是接下來的三個。
- 將長度除以 3 即可統計快照的記錄數。如果世界發生了變化，單獨的 GetLayerCount 稍後可能會給出不同的數字。

### 檢查相鄰單元格

```vb
# 檢查相鄰單元格
#
# 計算一個單元格中的非地球幾何記錄。
#
# Integer — GetStaticTiles 收到的三元組 graphic/Z/hue
# 的數量。在目前客戶端中考慮了Static、Multi、Item：多個相同高度的記錄分別統計。空方格/另一張牌給 0。這不是設備層數，不是樓層數，不是唯一高度數，也不是Boolean。

SUB Main()
    # 沒有記錄並不能證明土地的通過。錄音的存在也不能證明它是一面牆。

    # 沒有記錄並不能證明土地的通過。錄音的存在也不能證明它是一面牆。
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR count = UO.GetLayerCount(x, y, UO.WorldNum())
    IF count > 0 THEN
        UO.Print('Non-land geometry exists: ' + CStr(count))
    ELSE
        UO.Print('No loaded non-land records')
    END IF
END SUB
```

**參數與執行說明:**

- 沒有記錄並不能證明土地的通過。錄音的存在也不能證明它是一面牆。

---

[ru](API-UO-GetLayerCount) · [en](API-UO-GetLayerCount-en) · [uk](API-UO-GetLayerCount-uk) · [de](API-UO-GetLayerCount-de) · [fr](API-UO-GetLayerCount-fr) · [it](API-UO-GetLayerCount-it) · [es](API-UO-GetLayerCount-es) · [zh-tw](API-UO-GetLayerCount-zh-tw) · [ja](API-UO-GetLayerCount-ja) · [ko](API-UO-GetLayerCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

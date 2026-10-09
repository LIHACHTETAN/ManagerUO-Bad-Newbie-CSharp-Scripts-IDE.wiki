# UO.ObjAtLayerEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取指定層中指定載入角色的項目/容器。

## 完整語法

```text
UO.ObjAtLayerEx(LayerType:Any, PlayerID:Any) -> Integer
```

## 參數

- `LayerType` — 數字層號1..29。接受整數或數字字串，例如 26 或 "0x1A"。字串名稱 Rhand/ShopBuyRestock 和 bare 層常數此處不轉換為數字。使用一個號碼。
- `PlayerID` — Serial 字元/mobile、數字、hex 字串或可解析的物件名稱，例如 "self"/"lasttarget"。物品的Graphic/type或容器本身的ID不適合。

## 傳回值

Integer：圖層上的項目/容器的 serial 或當圖層為空/未知、編號無效或沒有載入 Mobile 時為 0。這不是 Boolean 或層數。

## 行為

- 讀取是本地的，沒有target、購買、開箱和網路請求。
- 檢查範圍 1..29。轉換不合適的字串參數可能會導致錯誤；不應傳遞任意圖層名稱來取代數字。
- 對於您自己的具有字串圖層名稱的角色，可以使用單獨的 UO.ObjAtLayer。請勿將 layer 與 world Z（靜態索引或甘普座標）混淆。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteClientApiCompatibility

透過本地Arg解析PlayerID和數位LayerType。

這是通用數位轉換器/serial，而不是ConvertLayer。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ObjAtLayerEx

在遊戲流上，它檢查層 1..29 並透過 ID 搜尋 Mobile。 FindItemByLayer讀取該mobile的插槽。

從插槽返回 serial，否則返回 0。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ObjAtLayerEx`.

這些範例展示了不同的儲存層以及對遺失結果的安全處理。


## 範例

### 接收商店容器並列出物品

```vb
SUB Main()
    # ShopBuyRestock：vendor layer 26（0x1A）。他自己不買任何東西。
    # lasttarget 必須包含所選 NPC 賣家的 ID。
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF

    # 數字被傳輸到 ObjAtLayerEx，而不是字串 ShopBuyRestock。
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("ShopBuyRestock container is not loaded")
        RETURN
    END IF
    UO.Print("Shop container ID: " + CStr(shop))

    # 僅直接載入內容。築巢不需要任何成本。
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        UO.Print(UO.GetName(item) + " | ID: " + CStr(item))
        UO.Print("Graphic: " + CStr(UO.GetType(item)))
        i = i + 1
    WEND
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**參數與執行說明:**

- LayerType=26; PlayerID=vendor; shop - serial 貨櫃。對於GetContent，傳輸的是shop，而不是層數。
- 此數組的索引從 0 到長度減去 1。每個元素都是serial。空數組意味著沒有立即載入元素；購買未完成。

### 選擇所需的graphic的產品並統計數量

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("Shop layer is not loaded")
        RETURN
    END IF
    # 示範 graphic 布料。替換所需的 graphic/type。
    VAR wantedType = 0x1766
    VAR stacks = 0
    VAR units = 0
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        IF UO.GetType(item) = wantedType THEN
            stacks = stacks + 1
            # GetQuantity 讀取特定堆疊中的單元數。
            units = units + UO.GetQuantity(item)
        END IF
        i = i + 1
    WEND
    UO.Print("Stacks: " + CStr(stacks) + " | Units: " + CStr(units))
END SUB
```

**參數與執行說明:**

- wantedType是graphic，而item是單獨專案的ID。 stacks 統計記錄/堆疊；units 新增其中的數量。
- 這是已收到數量的讀數，而不是未來購買所保證的餘額。這裡沒有指定價格。

### 透過完整的過程比較三個商店層

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    # 每一層都是單獨讀取的。下面的名字是簽名，數字是參數API。
    ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk")
    ShowVendorLayer(vendor, 27, "ShopBuy / NRstk")
    ShowVendorLayer(vendor, 28, "ShopSell / Sell")
END SUB

SUB ShowVendorLayer(vendor, layerNumber, caption)
    VAR container = UO.ObjAtLayerEx(layerNumber, vendor)
    IF container = 0 THEN
        UO.Print(caption + ": not loaded")
        RETURN
    END IF
    VAR items = UO.GetContent(container)
    UO.Print(caption + " | Container ID: " + CStr(container))
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**參數與執行說明:**

- ShowVendorLayer 被完整聲明。 vendor - ID NPC、layerNumber - 26/27/28、caption - 僅簽名。
- 客戶端可能不知道容器。 0 在 GetContent 之前檢查：顯式的 GetContent(0) 意味著要求地面上的物品，這裡不需要。

---

[ru](API-UO-ObjAtLayerEx) · [en](API-UO-ObjAtLayerEx-en) · [uk](API-UO-ObjAtLayerEx-uk) · [de](API-UO-ObjAtLayerEx-de) · [fr](API-UO-ObjAtLayerEx-fr) · [it](API-UO-ObjAtLayerEx-it) · [es](API-UO-ObjAtLayerEx-es) · [zh-tw](API-UO-ObjAtLayerEx-zh-tw) · [ja](API-UO-ObjAtLayerEx-ja) · [ko](API-UO-ObjAtLayerEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

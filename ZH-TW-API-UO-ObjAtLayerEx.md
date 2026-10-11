[Українська](API-UO-ObjAtLayerEx) · [Русский](RU-API-UO-ObjAtLayerEx) · [English](EN-API-UO-ObjAtLayerEx) · [Deutsch](DE-API-UO-ObjAtLayerEx) · [Français](FR-API-UO-ObjAtLayerEx) · [Italiano](IT-API-UO-ObjAtLayerEx) · [Español](ES-API-UO-ObjAtLayerEx) · [繁體中文](ZH-TW-API-UO-ObjAtLayerEx) · [日本語](JA-API-UO-ObjAtLayerEx) · [한국어](KO-API-UO-ObjAtLayerEx)

# UO.ObjAtLayerEx

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.ObjAtLayerEx(object? arg0, object? arg1);
```

讀取指定層中指定載入角色的項目/容器。

## 參數

- `LayerType` — 層的編號1..29。接受整數或數字字串，例如 26 或“0x1A”。字串名稱 Rhand/ShopBuyRestock 和裸層常數此處不轉換為數字。使用一個號碼。
- `PlayerID` — 字元序列/mobile，數字、十六進位字串或可解析的物件名稱，例如「self」/「lasttarget」。物品的圖形/type或容器本身的ID不合適。

## 傳回值

int：圖層上的項目/容器的serial，或0（如果圖層為空/未知、編號無效或沒有載入行動裝置）。這不是 bool 或層數。

## 行為

- 讀取是本地的，無目標、無購買、無開箱、無網路請求。
- 檢查範圍 1..29。轉換不合適的字串參數可能會導致錯誤；不應傳遞任意圖層名稱來取代數字。
- 單獨的UO.ObjAtLayer可用於具有字串圖層名稱的自訂字元。不要將圖層與worldZ、靜態索引或阿甘座標混淆。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。接收商店容器並列出產品 - 直接腳本

**參數與執行流程：**

- LayerType=26；玩家ID=供應商；商店 — serial 貨櫃。對於GetContent，傳遞的是店鋪，而不是層數。
- 此數組的索引從0到長度減去1。每個元素都是serial。空數組意味著沒有立即載入元素；購買未完成。

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。選擇所需graphic的商品並統計個數 - 腳本功能

**參數與執行流程：**

- wantedType是graphic，item是單一item的ID。堆疊計數記錄/堆疊；單位將其中的數字相加。
- 這是已收到數量的讀數，而不是未來購買所保證的餘額。這裡沒有指定價格。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。透過完整的過程比較三個商店層 - 腳本類

**參數與執行流程：**

- ShowVendorLayer 被完整聲明。供應商 - ID NPC、layerNumber - 26/27/28，標題 - 僅簽名。
- 客戶端可能不知道容器。 0 在 GetContent 之前檢查：明確的 GetContent(0) 意味著要求地面上的物品，這裡不需要。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

[Українська](API-UO-EquipDressSet) · [Русский](RU-API-UO-EquipDressSet) · [English](EN-API-UO-EquipDressSet) · [Deutsch](DE-API-UO-EquipDressSet) · [Français](FR-API-UO-EquipDressSet) · [Italiano](IT-API-UO-EquipDressSet) · [Español](ES-API-UO-EquipDressSet) · [繁體中文](ZH-TW-API-UO-EquipDressSet) · [日本語](JA-API-UO-EquipDressSet) · [한국어](KO-API-UO-EquipDressSet)

# UO.EquipDressSet

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.EquipDressSet();
```

備用名稱DressSavedSet：恢復同一套未命名的衣服。

## 參數

沒有參數。

## 傳回值

事實上，數字標誌int：1（滿足條件）-所有必要的請求都被本地接受或必要的層已經匹配； 0（未滿足條件）- 未撥號、未連接或至少一個請求被拒絕。註冊object？允許這個int。這不是ID、穿戴的物品數量或服務器確認。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 服裝：層數3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器：僅限1和2。頭髮、鬍鬚、背包、動物和銀行不包含在這些套裝中。
- 具體的serial已經加載的東西都記錄在自己的層中。再次儲存相同的名稱會取代該條目。空層也有意義：當恢復時，相應的佔用層將被釋放到自己的背包中。因此，已儲存的完全空集會從其圖層中刪除內容。
- 此集合儲存在運行時狀態中。呼叫本身不會建立文件，也不保證該集將被傳輸到另一個設定檔或新的運行時。首先，將所需的集合儲存為其使用狀態。載入/保存客戶端的一般狀態是一個單獨的機制。
- 目前和已儲存的 ID 之間的精確匹配將被跳過，而不會再次使用/引發。遺失的物品不會被類似的 type 取代。一項操作的失敗並不影響成功的操作，也不影響其他操作的嘗試；沒有自動回滾。需要連接和載入的東西。拆下後，就使用了真正的背包。
- UO.Set("equipfordress", 0)選擇使用該物品的請求（初始模式）；非零值 - 拾取/裝備。在兩種模式下都會檢查所需的耐磨層。已經穿戴過的物品無法透過重複使用來更換。 DressSpeed在接受請求後有效，提款另外尊重DropDelay。
- 即使失敗，Dress 和 Arm 也會傳回 null。請求已被接受的訊息並不表示伺服器已確認。對於依賴穿著的連續性，請以有限的期望檢查實際層數。
- [UO.SetDress](ZH-TW-API-UO-SetDress) · [UO.Dress](ZH-TW-API-UO-Dress) · [UO.DressSavedSet](ZH-TW-API-UO-DressSavedSet) · [UO.SetArm](ZH-TW-API-UO-SetArm) · [UO.Arm](ZH-TW-API-UO-Arm) · [UO.DressSpeed](ZH-TW-API-UO-DressSpeed)

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接使用-直接腳本

**參數與執行流程：**

- 所需的集必須提前保存在相同的運行時狀態。不要在每次恢復之前呼叫 SetDress/SetArm：這會用目前專案覆蓋目標。

```csharp
return UO.EquipDressSet();
```

### 2。名稱和查詢模式 - 腳本功能

**參數與執行流程：**

- 非零裝備選擇拾取/裝備； 350 — 毫秒DressSpeed。這些設定在範例結束後仍保留在執行時。脫下和穿上由服務生決定。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

### 3。完整的幫助程序腳本 - 腳本類

**參數與執行流程：**

- lasttarget — ID 應該包含在先前儲存的集合中的內容。控制層3表示鞋子，1表示右手。 AwaitSlot 透過 100 毫秒暫停進行 20 檢查，且不重複此指令。這僅確認所選項目，而不是整個集合。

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipDressSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

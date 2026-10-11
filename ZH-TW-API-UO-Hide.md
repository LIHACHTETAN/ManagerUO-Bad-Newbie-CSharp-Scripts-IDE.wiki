[Українська](API-UO-Hide) · [Русский](RU-API-UO-Hide) · [English](EN-API-UO-Hide) · [Deutsch](DE-API-UO-Hide) · [Français](FR-API-UO-Hide) · [Italiano](IT-API-UO-Hide) · [Español](ES-API-UO-Hide) · [繁體中文](ZH-TW-API-UO-Hide) · [日本語](JA-API-UO-Hide) · [한국어](KO-API-UO-Hide)

# UO.Hide

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Hide();
void UO.Hide(object? arg0);
```

從 ClassicUO 畫面中刪除已載入的項目或其他角色。幫助去除乾擾物體；適用於容器內的物品和貿易、紙娃娃及其小型設備槽中的裝備物品。

## 參數

- `serial` — 數字 serial 或其十六進位/十進位字串。這不是type。對於命名對象，首先透過GetSerial(name)取得數字字串。如果沒有參數，就會出現本地目標。

## 傳回值

void - 無回傳值。結果不能指定為serial、graphic/type、數量或true/false。資訊輸出到介面/日誌而不是返回到腳本。

## 行為

- Hide() 開啟本機十字準線並立即將控制權傳回給腳本。點擊紙娃娃上的物品、打開的容器中的物品或世界中的物體。 Escape 取消選擇。
- Hide(serial) ​​立即作用於已知的載入物件。傳遞特定堆疊/項目的serial，而不是graphic/type。無論數量如何，所選堆疊都會完全隱藏。
- 此項目保留在容器中：數量、擁有者、內容和伺服器狀態不會改變。 FindType/GetContent還能找到。隱藏不是搜尋過濾器、遺留、刪除、隱藏技能或伺服器端不可見性。
- 普通容器、交易視窗和戰利品網格不會繪製隱藏物品，也不接受對其進行點擊/拖曳。當重建並重新開啟視窗且使用相同的載入物件時，該標誌仍存在。
- 裝備的物品從紙娃娃、小槽和角色圖像中消失。它保持裝備狀態：伺服器上的圖層、裝甲和狀態不會改變。隱藏的長袍不再與內衣重疊。管理器中的角色圖像使用相同的標誌進行更新；實際設備清單仍然可用。
- Hide不隱藏自己的性格、土地和靜態。不存在的serial給了一條訊息。隱藏包本身不會關閉已開啟的內容窗口，也不會自動隱藏其中包含的每個項目。
- 目前API中沒有單獨的取消隱藏指令。隱藏屬於已載入的物件實例：將其從客戶端世界中刪除並再次載入（例如，重新連線時）會重置標誌。簡單地關閉/打開箱子並不能保證退回物品。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。隱藏打開的箱子中的物品 - 直接腳本

**參數與執行流程：**

- 沒有參數。點擊後，只有選取的項目消失；伺服器上寶箱的內容不會改變。

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

### 2。隱藏背包中找到的堆疊 - 腳本函數

**參數與執行流程：**

- Hide 接收搜尋結果的ID，而不是0x0EED。如果沒有結果，則不執行呼叫。 Hide 中的單位無法與true/false 進行比較。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。隱藏已儲存物件中的特定項目 - 腳本類

**參數與執行流程：**

- 命名物件先透過GetSerial解析。檢查Exists意味著存在於記憶體中，未成功隱藏或可用於傳輸。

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。從圖像中移除長袍，將其保留 - 直接腳本

**參數與執行流程：**

- 22 是层数，而不是serial 或type。首先ObjAtLayer接收serial，然后Hide隐藏该特定事物的图像。未執行物品的移除和轉移；重新開啟 paperdoll 不會取消隱藏它。

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

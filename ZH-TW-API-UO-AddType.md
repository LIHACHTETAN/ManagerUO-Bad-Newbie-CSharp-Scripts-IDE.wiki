[Українська](API-UO-AddType) · [Русский](RU-API-UO-AddType) · [English](EN-API-UO-AddType) · [Deutsch](DE-API-UO-AddType) · [Français](FR-API-UO-AddType) · [Italiano](IT-API-UO-AddType) · [Español](ES-API-UO-AddType) · [繁體中文](ZH-TW-API-UO-AddType) · [日本語](JA-API-UO-AddType) · [한국어](KO-API-UO-AddType)

# UO.AddType

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AddType(object? arg0);
void UO.AddType(object? arg0, object? arg1);
```

儲存項目或正文圖形類型mobile的友善名稱。例如，在UO.AddType("bandage", 0x0E21)之後，您可以透過名稱「bandage」搜尋或使用繃帶，而無需在每行重複數字type。這是設定一個名稱→圖形映射，而不是建立一個專案或記住一個特定的ID。

## 參數

- `name` - 引號中必需的字串 - 您的型別名稱。邊緣空間被刪除，大小寫並不重要：「Bandage」和「bandage」是一個條目。空字串、數字名稱、任意單字、符號 |和控製字元是禁止的。這是參數值，而不是新變數或UO指令：後續呼叫也需要引號。
- `type` - 可選int 0..65535：圖形/type，例如0x0E21或3617。帶有十進制/十六進制數字的字串或已保存類型的名稱是可接受的；後者複製其當前號碼，不會在名稱之間創建連接。不接受0x40001001形式的ID、負數、分數和未知名稱。如果沒有參數，則會出現選擇遊標：按一下載入的項目，包括容器內部，或mobile。保存所選物件的圖形；地面和靜電磁磚不適合。

## 傳回值

void - 無回傳值。單獨寫一行，不帶var結果=，也不與true/1比較。此指令不傳回所選的 type、serial 或成功標誌。用滑鼠取消時，保留舊條目；如果之前沒有名稱，則它仍然是未定義的。下一行腳本在正常取消後運行，因此假設使用者確實選擇了新項目，則不會自動觸發該操作。

## 行為

- AddType(name, type) 形式立即儲存數字，無需遊標，也無需網路操作。具有相同名稱的重複會取代其類型。錯誤的值不會破壞先前的條目。表格AddType(姓名)正在等待選擇； Esc、用另一個操作替換遊標或不合適的目標使條目保持不變。強制停止腳本會中斷等待並僅釋放屬於它的遊標。
- 類型名稱與AddObject分開：同一個單字可以代表FindType中的type和UseObject中的serial。 AddType("supply", 0x0E21) 本身並不會使 UseObject("supply") 有效。對於特定項目，使用AddObject/GetSerial；對於一系列項目 - AddType 和參數 type。
- 名稱在參數中解析 type 在 FindType （所有形式）， FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround 和 WaitTargetObjectType。 In型掩模 GetMobiles/FindAnyType/WaitTarget 名稱可以透過組合 | 或數組；惡名規則仍然是分開的。單字“人類”/“接近”和其他過濾器 FindMobile 不被覆蓋。
- 僅儲存圖形，不儲存顏色、數量、容器、項目名稱、圖層或屬性。同一類型不同顏色的兩個項目需要在搜尋中使用單獨的顏色。該條目並不確認該項目目前存在、可用，或伺服器將允許該操作。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。舉起一堆發現的金子 - 直接腳本

**參數與執行流程：**

- gold_stack - 名稱； 0x0EED – 圖形金。 FindType：-1 - 任何顏色，ground - 地球，2 - 搜尋半徑。傳回字串 serial 或空字串。
- MoveItem接收找到的serial，整個堆疊的0，以及backpack作為目的地。這是一堆，而不是半徑內的所有堆疊。轉帳的可用性和實際結果取決於伺服器；類型定義本身不攜帶任何內容。

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。僅在生命值低時使用繃帶 - 腳本功能

**參數與執行流程：**

- 字串編號0x0E21儲存為int圖形。 Life/MaxHP 比較HP 字元。 FindType遞歸查找背包中任意顏色； -1 距離使用標準搜尋行為。
- self是應用的目的，FindType之後的繃帶是帶有serial的變數。目標的隊列在使用該項目之前準備好。腳本發送用法，並不斷言處理已經完成；治療計時器/規則取決於伺服器。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。將您的工具分配給滑鼠，將其作為單獨的過程應用 - 腳本類

**參數與執行流程：**

- Main 僅包含名稱，因此遊標開啟。保存的是工具類型，而不是其ID，也不是其顏色。 UseSavedTool 是一個正常的獨立程式C#，不是內建指令。
- UseType 在背包中搜尋任意顏色的已儲存類型的實例並使用它；如果缺失，則傳回 int serial 或 0。如果該名稱從未定義過，則這是一個參數錯誤，而不是0的結果。取消分配後，Main 不會呼叫UseSavedTool。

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

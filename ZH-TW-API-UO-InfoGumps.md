[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

不含參數，開啟活動伺服器指南清單；有一個參數 - 所選阿甘的詳細檢查員。

## 參數

- `gump` - 可選的視窗選擇器。 int 或數字字串：首先尋找精確的 GumpID/serial 匹配，然後尋找具有 0 的索引。 -1是這個腳本選擇的gump，如果它不存在，則當前清單中的最後一個。其他負數int保留32位ID。這是一個選擇器，與 NumGump* 中嚴格的 GumpIndex 相反。

## 傳回值

void - 不回傳任何內容。結果不應解釋為伺服器或bool的確認。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 檢查器顯示 serial/GumpID、位置、尺寸、頁面、按鈕及其 ButtonID、開關、輸入欄位和控制樹。可以選擇和複製文字。
- 不含參數的InfoGump使用所選/最後一個視窗。不含參數的InfoGumps顯示所有視窗的索引表和ID。這兩個指令的參數都會開啟一個視窗的詳細檢查器。
- 開啟詳細檢查器使正在檢查的阿甘被選取為SendGumpSelect(buttonId)。如果沒有窗口，則顯示一則訊息；這不會返回bool。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。開啟檢查器-直接腳本

**參數與執行流程：**

- 沒有參數：InfoGump顯示所選/最後一個窗口，InfoGumps顯示窗口列表。

```csharp
UO.InfoGumps();
```

### 2。探索具體的ID——腳本函數

**參數與執行流程：**

- 0x87654321 是ID 具有最高有效位元的範例。它被精確地比較並且不被最後一個視窗取代。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

### 3。查看列表，然後是特定視窗-腳本類

**參數與執行流程：**

- 第一次呼叫顯示列表。然後讀取第一個視窗的GumpID，開啟詳細檢查器；如果ID相同，則選擇第一個符合。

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

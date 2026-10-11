[Українська](API-UO-GumpAutoTextEntry) · [Русский](RU-API-UO-GumpAutoTextEntry) · [English](EN-API-UO-GumpAutoTextEntry) · [Deutsch](DE-API-UO-GumpAutoTextEntry) · [Français](FR-API-UO-GumpAutoTextEntry) · [Italiano](IT-API-UO-GumpAutoTextEntry) · [Español](ES-API-UO-GumpAutoTextEntry) · [繁體中文](ZH-TW-API-UO-GumpAutoTextEntry) · [日本語](JA-API-UO-GumpAutoTextEntry) · [한국어](KO-API-UO-GumpAutoTextEntry)

# UO.GumpAutoTextEntry

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.GumpAutoTextEntry(object? arg0, object? arg1);
```

在第一個合適的伺服器群組中設定元素的值一次；如果該元素尚不存在，則節省等待。

## 參數

- `TextEntryID` - int - 對應型別元素的確切ID。這不是索引，不是 GumpID，也不是 serial 視窗； 0 是通常的ID，沒有替換第一個元素。
- `Value` - string - 欄位文本，包括用於清除的空白行。保留對欄位本身的長度和允許的字元的限制。

## 傳回值

void - 不回傳任何內容：既不成功，也不回傳新值，也不回傳伺服器確認。

## 行為

- 首先檢查當前介面順序中的現有窗口，然後檢查新的或更新的伺服器佈局。在類型和 ID 的第一個匹配上觸發一次。對於特定窗口，使用 NumGump* 和索引。
- 所有待處理欄位都會在自動按鈕回應之前套用。在一個腳本中重複相同類型和ID會取代尚未執行的值。限制 — 1024 待處理的客戶端欄位；超過會導致腳本錯誤。
- 正常完成過程可節省等待時間。用他的名字取消所有者或 Terminate可以消除他的等待；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。
- 受字段限制的文字可以縮短或拒絕；找到的元素仍然消耗一次性操作。該命令不發送按鈕回應，也不等待伺服器。要檢查，請使用GetGumpInfo/NumGumpTextEntry。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。立即填充-直接腳本

**參數與執行流程：**

- 第一個參數33是所需元素的範例ID；將其替換為 InfoGump 中的真實ID。第二個是要設定的值。如果沒有元素，則操作保持待定狀態。

```csharp
UO.GumpAutoTextEntry(33, "500");
```

### 2。打開前填充 - 腳本函數

**參數與執行流程：**

- 33是元素的ID，100是確認ButtonID的範例，0x40001234是開啟表單的物件的serial。將所有三個值替換為您自己的值。即使視窗稍後到達，該欄位也會在答案之前填寫。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3。替換待處理值 - 腳本類

**參數與執行流程：**

- 兩個呼叫都使用ID33。如果該元素尚未出現，則套用最後一個值。如果視窗已打開，則這兩項變更都會立即按順序執行。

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```

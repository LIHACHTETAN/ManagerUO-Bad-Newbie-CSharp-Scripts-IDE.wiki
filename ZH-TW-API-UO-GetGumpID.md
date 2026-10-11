[Українська](API-UO-GetGumpID) · [Русский](RU-API-UO-GetGumpID) · [English](EN-API-UO-GetGumpID) · [Deutsch](DE-API-UO-GetGumpID) · [Français](FR-API-UO-GetGumpID) · [Italiano](IT-API-UO-GetGumpID) · [Español](ES-API-UO-GetGumpID) · [繁體中文](ZH-TW-API-UO-GetGumpID) · [日本語](JA-API-UO-GetGumpID) · [한국어](KO-API-UO-GetGumpID)

# UO.GetGumpID

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetGumpID(object? arg0);
```

從伺服器 Gump 索引中讀取 GumpID 視窗類型 ID。

## 參數

- `GumpIndex` — 強制 int — 活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；行動前檢查GetGumpID/GetGumpSerial。

## 傳回值

int — 32 位元視窗類型識別碼 GumpID。 0 是無效索引（serial=0 也可能存在於視窗本身）。當最高位被置位時，int為負數：以Hex(value)顯示。這不是主題的type或索引。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 對於符合的 serial/GumpID 對，請使用 GetGumpInfo：info[0] 和 info[1] 欄位。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。以十六進位顯示 ID - 直接腳本

**參數與執行流程：**

- 0是伺服器清單的第一個索引。 Hex 儲存負int 的位表示。

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2。檢查清單邊界 - 腳本函數

**參數與執行流程：**

- 對於不可變列表，計數位於最後一個索引之後，因此缺少=0。最後一個有效索引是 count-1。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3。透過已知的ID - 腳本類別尋找開啟的窗口

**參數與執行流程：**

- 0x999是ID的一個例子；將其替換為所需視窗的實際ID。索引、ID和serial所有者是不同的值。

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```

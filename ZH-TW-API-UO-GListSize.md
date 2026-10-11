[Українська](API-UO-GListSize) · [Русский](RU-API-UO-GListSize) · [English](EN-API-UO-GListSize) · [Deutsch](DE-API-UO-GListSize) · [Français](FR-API-UO-GListSize) · [Italiano](IT-API-UO-GListSize) · [Español](ES-API-UO-GListSize) · [繁體中文](ZH-TW-API-UO-GListSize) · [日本語](JA-API-UO-GListSize) · [한국어](KO-API-UO-GListSize)

# UO.GListSize

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GListSize();
```

計算臨時清單中的命名條目以檢查是否為空或限制暴力。

## 參數

沒有參數。

## 傳回值

int >= 0 — 唯一名稱的數量，而不是堆疊中的項目或單元的數量。

## 行為

- 此清單屬於運行時實例。其他腳本運行有自己的清單。 GList不是共用的跨設定檔儲存空間；這些指令不會寫入文件，也不會進入已儲存的設定檔狀態。新的運行時得到一個空列表。它也不是var/變數聲明，也不是UO.SetGlobal。
- 新名稱添加到末尾。重複不區分大小寫的名稱會取代其原始位置的含義和拼字。閱讀不會刪除任何內容。如果您需要穩定的索引，則無法在搜尋過程中清除或新增記錄。
- 操作是本地的：沒有資料包、沒有物件搜尋、沒有延遲。 Set/Get 依序找出名稱；對於較大的集合，請使用字典。沒有單獨的命令用於刪除該系列中的一個鍵；清除會清除所有條目。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 GListSize - 1 - 直接脚本

**參數與執行流程：**

- 空集會在處理規則之前停止該程序。

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 GListSize — 2 — 腳本函數

**參數與執行流程：**

- 這兩個規則在索引0和1上迭代；條件 i < Size 不允許存取索引 2。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 GListSize - 3 - 場景類

**參數與執行流程：**

- 替換BANDAGE不會增加名稱數量；前後尺寸為2。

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

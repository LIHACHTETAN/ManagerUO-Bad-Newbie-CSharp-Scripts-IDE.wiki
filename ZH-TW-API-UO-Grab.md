[Українська](API-UO-Grab) · [Русский](RU-API-UO-Grab) · [English](EN-API-UO-Grab) · [Deutsch](DE-API-UO-Grab) · [Français](FR-API-UO-Grab) · [Italiano](IT-API-UO-Grab) · [Español](ES-API-UO-Grab) · [繁體中文](ZH-TW-API-UO-Grab) · [日本語](JA-API-UO-Grab) · [한국어](KO-API-UO-Grab)

# UO.Grab

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

將項目傳輸到指定/接收容器，或開啟項目選擇。

## 參數

- `id` — 項目的序號/別名。沒有參數，互動式選擇就開始了；只要有一個參數1，就採用該項目的單位。
- `item` — 項目的序號/別名。沒有參數，互動式選擇就開始了；只要有一個參數1，就採用該項目的單位。
- `ObjID` — 項目的序號/別名。沒有參數，互動式選擇就開始了；只要有一個參數1，就採用該項目的單位。
- `amount` — 在表格中 2..4 — 數量作為第一個參數，然後是項目。 0 根據規則表示整個堆疊 MoveItem;不要使用 Grab(item) 表單更改訂單。
- `Count` — 在表格中 2..4 — 數量作為第一個參數，然後是項目。 0 根據規則表示整個堆疊 MoveItem;不要使用 Grab(item) 表單更改訂單。
- `container` - 僅表格 3/4：明確賦值。沒有它 - 狀態。 ReceivingContainer，如果>0，否則backpack。目的地中的self/my/backpack線表示背包； ground - 接地。
- `timeout` - 4 僅形式，毫秒。發送至CompactMoveItem等待確認；座標ground取自self，容器 - 0xFFFF/0xFFFF/0。

## 傳回值

數位標誌int：1－接受互動選擇，或依照選擇的形式接受/確認轉帳；0 - 失敗/沒有適當的物品。無爭議結果並不意味著該項目已被轉移。

## 行為

- CompactGrab保留歷史形式Grab(item)=1單位。沒有超時的表單使用CompactMoveItem，無需強制確認等待；超時的形式指定UO.Wait=true。
- 串行0立即給出0。未解決/不適當的物件由MoveItem進一步檢查。伺服器規則、堆疊數量和目前容器會影響結果。三/四個參數不是放置座標。
- amount<=0 請求整個堆疊。在有超時的表單中，負暫停變為0，但至少執行一次本地檢查；檢查UO.Wait(10)之間。部分轉移透過初始數量的減少來確認，完全轉移透過分配來確認，對於groundX/Y/Z。這是對世界狀況的觀察，而不是來自 ID 請求的新協定回應；已經合適的狀態可以立即給出1。即使請求可能已經發送，超時也會給出0。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將項目傳輸到指定/接收容器，或開啟項目選擇。

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- CompactGrab保留歷史形式Grab(item)=1單位。沒有超時的表單使用CompactMoveItem，無需強制確認等待；超時的形式指定UO.Wait=true。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 串行0立即給出0。未解決/不適當的物件由MoveItem進一步檢查。伺服器規則、堆疊數量和目前容器會影響結果。三/四個參數不是放置座標。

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

[Українська](API-UO-GetRun) · [Русский](RU-API-UO-GetRun) · [English](EN-API-UO-GetRun) · [Deutsch](DE-API-UO-GetRun) · [Français](FR-API-UO-GetRun) · [Italiano](IT-API-UO-GetRun) · [Español](ES-API-UO-GetRun) · [繁體中文](ZH-TW-API-UO-GetRun) · [日本語](JA-API-UO-GetRun) · [한국어](KO-API-UO-GetRun)

# UO.GetRun

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetRun();
int UO.GetRun(object? arg0);
```

檢查最後已知方向 mobile 上的運行標誌。

## 參數

- `id` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。 U GetRun 還有一個表格 GetRun（） 為了 self.
- `ObjID` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。 U GetRun 還有一個表格 GetRun（） 為了 self.
- `MobID` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。 U GetRun 還有一個表格 GetRun（） 為了 self.

## 傳回值

int 1 - 加载的mobile具有Direction.Running属性。 int 0 - 属性丢失，对象不是 mobile、未知或已删除。停止後可以保留最後運行的標誌。這不是路線的活動，也不是速度或剩餘步數。要移動self，也請使用Moving()。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。
- 停止後可以保留最後運行的標誌。這不是路線的活動，也不是速度或剩餘步數。要移動 self 也可以使用 Moving()。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- self 參數明確選擇其字元。狀態 - 僅1/0。
- 停止後可以保留最後運行的標誌。這不是路線的活動，也不是速度或剩餘步數。要移動 self 也可以使用 Moving()。

```csharp
var state = UO.GetRun("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

### 2。檢查選定的mobile - 腳本功能

**參數與執行流程：**

- IsNpc 排除主體和未知客體。 target 儲存單一serial，而不是對不斷變化的lasttarget 的即時引用。
- 結果引用 Direction.Running 欄位。僅在客戶端收到適當的狀態後才會更新資料。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetRun(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。比較暫停前後的狀態 - 腳本類

**參數與執行流程：**

- UO.Wait(500) — 以毫秒為單位暫停。之後，單獨檢查mobile是否仍然存在。
- 比較兩個影像。可能會錯過中間的更改，並且這不是對伺服器事件的連續訂閱。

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetRun(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetRun(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

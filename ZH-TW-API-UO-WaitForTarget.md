[Українська](API-UO-WaitForTarget) · [Русский](RU-API-UO-WaitForTarget) · [English](EN-API-UO-WaitForTarget) · [Deutsch](DE-API-UO-WaitForTarget) · [Français](FR-API-UO-WaitForTarget) · [Italiano](IT-API-UO-WaitForTarget) · [Español](ES-API-UO-WaitForTarget) · [繁體中文](ZH-TW-API-UO-WaitForTarget) · [日本語](JA-API-UO-WaitForTarget) · [한국어](KO-API-UO-WaitForTarget)

# UO.WaitForTarget

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.WaitForTarget(object? maxWaitTimeMS);
```

等待活動目標遊標在超時時間內出現。

## 參數

- `maxWaitTimeMS` — 最長等待時間（以毫秒為單位）。零和負值會立即進行檢查；這不是無休止的等待。

## 傳回值

int 1 — 驗證期間遊標處於活動狀態； 0 - 無遊標逾時。本地回調目標也滿足此測試。這並不是確認已準備好的WaitTarget的使用：自動回應可能在檢查之前就已經用完遊標了。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 檢查在腳本執行緒中暫停最多 25 毫秒來執行，並且可以透過停止來中斷。
- 該方法本身不會建立十字準線或選擇目標。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.WaitForTarget(3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1。等待技能視線-直接腳本

**參數與執行流程：**

- MaxWaitTimeMS=3000，則選擇 self。
- WaitTargetSelf 未預設：此範例明確回答。

```csharp
UO.UseSkill("Anatomy");
if (Truth(UO.WaitForTarget(3000)))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。一鍵檢查-腳本功能

**參數與執行流程：**

- MaxWaitTimeMS=0.
- 準備好 - 1 或 0；沒有長時間的停頓。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ready = UO.WaitForTarget(0);
    UO.Print(Convert.ToString(ready));
    return null;
}
```

### 3。處理超時 - 腳本類

**參數與執行流程：**

- 500 - 半秒。
- 沒有視線可能意味著操作失敗或正在自動處理：檢查遊戲日誌。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.WaitForTarget(500) == 0))
        {
            UO.CancelWaitTarget();
            UO.Print("Cursor did not arrive");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

### `UO.WaitForTarget(maxWaitTimeMS)` — `UO.WaitForTarget(Any)`

**參數:** `maxWaitTimeMS` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#helper-65df593943a129e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting`](ZH-TW-Runtime-Helpers-A#helper-ace2f0e0c4f1f2b4): `bridge.WaitUntilTargeting(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

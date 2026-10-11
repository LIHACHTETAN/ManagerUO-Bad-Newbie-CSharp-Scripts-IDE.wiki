[Українська](API-UO-SetSkillLockState) · [Русский](RU-API-UO-SetSkillLockState) · [English](EN-API-UO-SetSkillLockState) · [Deutsch](DE-API-UO-SetSkillLockState) · [Français](FR-API-UO-SetSkillLockState) · [Italiano](IT-API-UO-SetSkillLockState) · [Español](ES-API-UO-SetSkillLockState) · [繁體中文](ZH-TW-API-UO-SetSkillLockState) · [日本語](JA-API-UO-SetSkillLockState) · [한국어](KO-API-UO-SetSkillLockState)

# UO.SetSkillLockState

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetSkillLockState(object? arg0, object? arg1);
```

請求更改技能模式。

## 參數

- `SkillName` - 所需技能：客戶端資料中的名稱，例如“採礦”或“動物傳說”，或從 0 到 Skills.Length−1 的十進制索引，數字或字串。名稱的大小寫並不重要，尾隨空格將被刪除，_ 將被替換為空格。此索引不是主題的ID或1的索引。數字字串始終表示索引。
- `skillState` — 強制模式：0 — 增加，1 — 減少，2 — 阻止。這是三個程式碼，不是 bool； true/false 不會取代所有模式的名稱。

## 傳回值

void - 無回傳值。結果不能用作成功/錯誤或與 true 進行比較。隨後的讀取顯示的是本機模型，而不是伺服器的確認。

## 行為

- 有效請求透過GameActions發送一個資料包並立即更改本地模式。伺服器可以應用自己的限制；不能保證技能或統計資料的提高。如果沒有包，未知的技能、無效的索引/模式和遺失的字元將被忽略。
- 所需技能：客戶端資料中的名稱，例如“採礦”或“動物傳說”，或從 0 到 Skills.Length−1 的十進制索引、數字或字串。名稱的大小寫並不重要，尾隨空格將被刪除，_ 將被替換為空格。此索引不是主題的ID或1的索引。數字字串始終表示索引。
- ExecuteClientApiCompatibility 選擇指令分支。 Text 讀取技能選擇器，Arg 讀取數字和模式。不可轉換的參數可能會使呼叫失敗並出現轉換錯誤。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取並輸出-直接腳本

**參數與執行流程：**

- 在範例中，選擇器和錄製時的模式均已明確指定。第一行按名稱選擇技能或按數字選擇特徵。 Print 僅顯示結果。

```csharp
var selector = "Mining";
var mode = 2;
UO.SetSkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

### 2。應用條件或比較 - 腳本函數

**參數與執行流程：**

- 以閾值95.1和模式0/1/2為例。 −1 在改變模式之前被檢查。寫入後，只讀取本機副本；它不等待伺服器回應。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetSkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 所有幫助程序代碼都在 Main 下面給出。選擇器選擇技能/特性，模式設定錄製模式。 ReadValue/ReadMode 傳回原數； ApplyMode 檢查參數，執行操作，且不傳回值。閱讀範例中的UO.Wait(1000)將兩張圖片分開。

## 技能

[技能](ZH-TW-Skill-Catalog)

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SetSkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

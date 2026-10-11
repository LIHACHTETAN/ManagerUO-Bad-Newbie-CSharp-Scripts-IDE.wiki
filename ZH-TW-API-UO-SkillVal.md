[Українська](API-UO-SkillVal) · [Русский](RU-API-UO-SkillVal) · [English](EN-API-UO-SkillVal) · [Deutsch](DE-API-UO-SkillVal) · [Français](FR-API-UO-SkillVal) · [Italiano](IT-API-UO-SkillVal) · [Español](ES-API-UO-SkillVal) · [繁體中文](ZH-TW-API-UO-SkillVal) · [日本語](JA-API-UO-SkillVal) · [한국어](KO-API-UO-SkillVal)

# UO.SkillVal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

讀取技能或其模式/成長的遺留價值。

## 參數

- `variant` - 可選int：0 - 有效值（預設），1 - 基礎值，2 - 從運行時第一次讀取此技能開始增加基礎值，3 - 阻擋模式。
- `skillName` — 運行時字典skillNameToSkillId中的名稱，例如「Mining」。大小寫並不重要，但空格不會被修剪，_ 也不會被替換。此遺留函數中的數字文字不是索引；而是索引。未知名稱會顯示一則訊息並給出0。
- `skill` — 運行時字典skillNameToSkillId中的名稱，例如「Mining」。大小寫並不重要，但空格不會被修剪，_ 也不會被替換。此遺留函數中的數字文字不是索引；而是索引。未知名稱會顯示一則訊息並給出0。

## 傳回值

int： 選項 0/1/2 - 十分之幾的技能點數（951 = 95.1）；選項 3 - 模式 0/1/2 任何一個 -1，如果沒有玩家/技能。未知名稱/變體給出 0。選項 2 如果 base 低於已儲存的基準運行時間（包括缺少 Player 和 base= 的情況），則可以為負數0。這不是 bool.

## 行為

- 在選擇變體之前，會取得SkillBaseVal，如果是第一次讀取技能，則會儲存基線。因此，即使讀取variant=0/1/3，也為未來的成長variant=2設定了起點。
- 不正確的變體會顯示一則訊息並給出0，但基線可能已經建立。 GetSkillValue/GetSkillCurrentValue值是透過double眼鏡測量的，並且具有不同的刻度。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取技能或其模式/成長的遺留價值。

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 在選擇變體之前，會取得SkillBaseVal，如果是第一次讀取技能，則會儲存基線。因此，即使讀取variant=0/1/3，也為未來的成長variant=2設定了起點。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不正確的變體會顯示一則訊息並給出0，但基線可能已經建立。 GetSkillValue/GetSkillCurrentValue值是透過double眼鏡測量的，並且具有不同的刻度。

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

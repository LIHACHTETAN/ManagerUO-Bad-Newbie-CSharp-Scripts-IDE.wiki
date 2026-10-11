[Українська](API-UO-ResetProfile) · [Русский](RU-API-UO-ResetProfile) · [English](EN-API-UO-ResetProfile) · [Deutsch](DE-API-UO-ResetProfile) · [Français](FR-API-UO-ResetProfile) · [Italiano](IT-API-UO-ResetProfile) · [Español](ES-API-UO-ResetProfile) · [繁體中文](ZH-TW-API-UO-ResetProfile) · [日本語](JA-API-UO-ResetProfile) · [한국어](KO-API-UO-ResetProfile)

# UO.ResetProfile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ResetProfile();
```

將活動設定檔重設為預設值。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ResetProfile 原因 ProfileManager.ResetCurrentProfileToDefault;如果沒有活動的設定文件，則會顯示錯誤。更改本地設置，因此保存的用戶值可能會遺失。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將活動設定檔重設為預設值。

```csharp
UO.ResetProfile();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ResetProfile 原因 ProfileManager.ResetCurrentProfileToDefault;如果沒有活動的設定文件，則會顯示錯誤。更改本地設置，因此保存的用戶值可能會遺失。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

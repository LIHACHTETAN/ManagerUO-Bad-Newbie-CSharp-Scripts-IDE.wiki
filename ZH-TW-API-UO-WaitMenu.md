[Українська](API-UO-WaitMenu) · [Русский](RU-API-UO-WaitMenu) · [English](EN-API-UO-WaitMenu) · [Deutsch](DE-API-UO-WaitMenu) · [Français](FR-API-UO-WaitMenu) · [Italiano](IT-API-UO-WaitMenu) · [Español](ES-API-UO-WaitMenu) · [繁體中文](ZH-TW-API-UO-WaitMenu) · [日本語](JA-API-UO-WaitMenu) · [한국어](KO-API-UO-WaitMenu)

# UO.WaitMenu

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

最多註冊三個一次性菜單掛鉤。

## 參數

- `prompt` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `MenuCaption` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `prompt1` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `prompt2` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `prompt3` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `choice` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `ElementCaption` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `choice1` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `choice2` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `choice3` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 每對都傳遞給 _manager.AddMenuHook（提示，選擇，false）。註冊形式為2/4/6參數。 false表示一次性掛鉤；AutoMenu/雙參數VendorMenu 使用常數鉤子。
- 在選單出現之前不會阻止腳本。當選單合適時，Hook被管理者消費；伺服器執行的結果不回傳。對於選單使用 WaitingMenu，對於掛鉤 - MenuHookPresent。
- 對於選單/選擇形式，管理者選擇第一個標題包含提示的選單，不區分大小寫； SessionMenu 選擇名稱中包含 choice 的第一個項目，也不區分大小寫。空白文字適合任何人；數位文字是名稱的片段，而不是索引。成功選擇會發送回應並關閉本地選單。一次性鉤子選擇成功後才會刪除；留下永久的鉤子。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 最多註冊三個一次性菜單掛鉤。

```csharp
UO.WaitMenu("Craft", "Tools");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 每對都傳遞給 _manager.AddMenuHook（提示，選擇，false）。註冊形式為2/4/6參數。 false表示一次性掛鉤；AutoMenu/雙參數VendorMenu 使用常數鉤子。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在選單出現之前不會阻止腳本。當選單合適時，Hook被管理者消費；伺服器執行的結果不回傳。對於選單使用 WaitingMenu，對於掛鉤 - MenuHookPresent。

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```

[Українська](API-UO-AutoMenu) · [Русский](RU-API-UO-AutoMenu) · [English](EN-API-UO-AutoMenu) · [Deutsch](DE-API-UO-AutoMenu) · [Français](FR-API-UO-AutoMenu) · [Italiano](IT-API-UO-AutoMenu) · [Español](ES-API-UO-AutoMenu) · [繁體中文](ZH-TW-API-UO-AutoMenu) · [日本語](JA-API-UO-AutoMenu) · [한국어](KO-API-UO-AutoMenu)

# UO.AutoMenu

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

註冊持久性選單掛鉤：當出現具有適當標題的伺服器選單時，用戶端選擇適當的項目。呼叫不開啟選單，也不同步等待。

## 參數

- `prompt` — 伺服器選單標題的子字串。
- `choice` — 選單項目簽署的子字串。

## 傳回值

`void`。該呼叫僅註冊一個鉤子，不會報告是否找到選單或是否成功選擇該項目。

## 行為

- 每次更新客戶端時，該鉤子都會尋找尚未關閉且標題包含`prompt`的伺服器選單。如果找到簽名包含`choice`的項目，則客戶端選擇它。該鉤子在選擇後仍保持註冊狀態，因此它將在後續匹配的選單中起作用。您可以使用`UO.CancelMenu()`刪除鉤子。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。等待標題為“選擇材料”的選單，然後選擇帶有文字“銅”的項目。 - 直接腳本

**參數與執行流程：**

- 等待標題為“選擇材料”的選單，然後選擇帶有文字“銅”的項目。

```csharp
UO.AutoMenu("Choose material", "Copper");
```

### 2。子字串的比較不區分大小寫； hook 也會影響後續符合的選單。 - 腳本功能

**參數與執行流程：**

- 子字串的比較不區分大小寫； hook 也會影響後續符合的選單。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

### 3。在此任務期間註冊一個掛鉤，然後刪除該客戶端的所有掛鉤。 - 腳本類

**參數與執行流程：**

- 在此任務期間註冊一個掛鉤，然後刪除該客戶端的所有掛鉤。
- 在選單出現之前可以執行其他腳本操作。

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```

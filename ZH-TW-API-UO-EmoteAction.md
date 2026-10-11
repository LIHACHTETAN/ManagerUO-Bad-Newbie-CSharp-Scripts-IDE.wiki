[Українська](API-UO-EmoteAction) · [Русский](RU-API-UO-EmoteAction) · [English](EN-API-UO-EmoteAction) · [Deutsch](DE-API-UO-EmoteAction) · [Français](FR-API-UO-EmoteAction) · [Italiano](IT-API-UO-EmoteAction) · [Español](ES-API-UO-EmoteAction) · [繁體中文](ZH-TW-API-UO-EmoteAction) · [日本語](JA-API-UO-EmoteAction) · [한국어](KO-API-UO-EmoteAction)

# UO.EmoteAction

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.EmoteAction(object? arg0);
```

將角色動作/動畫字串名稱傳送到GameActions.EmoteAction。

## 參數

- `action`－動作名稱，如鞠躬或敬禮；轉換為string。動作辨識由GameActions執行。

## 傳回值

void - 無回傳值。

## 行為

- 這是一個角色動作，而不是把一句話印在雜誌上。該命令不返回伺服器確認，也不等待動畫。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。弓 - 直接腳本

**參數與執行流程：**

- 動作名稱為弓。

```csharp
UO.EmoteAction("bow");
```

### 2。歡迎 — 腳本函數

**參數與執行流程：**

- 動作名稱 salute 已傳遞。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EmoteAction("salute");
    return null;
}
```

### 3。變數名稱 - 腳本類

**參數與執行流程：**

- 傳遞操作字串時不指派物件目標。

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

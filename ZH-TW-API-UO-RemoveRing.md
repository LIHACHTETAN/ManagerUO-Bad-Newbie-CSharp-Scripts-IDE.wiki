[Українська](API-UO-RemoveRing) · [Русский](RU-API-UO-RemoveRing) · [English](EN-API-UO-RemoveRing) · [Deutsch](DE-API-UO-RemoveRing) · [Français](FR-API-UO-RemoveRing) · [Italiano](IT-API-UO-RemoveRing) · [Español](ES-API-UO-RemoveRing) · [繁體中文](ZH-TW-API-UO-RemoveRing) · [日本語](JA-API-UO-RemoveRing) · [한국어](KO-API-UO-RemoveRing)

# UO.RemoveRing

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.RemoveRing();
```

請求從 Ring 層移除一個項目。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 呼叫Unequip（「響鈴」）。 ConvertLayer 選擇數字層、橋。 Unequip請求轉移到背包。
- 舊指令內部 Unequip (1/0) 的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，則請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求從 Ring 層移除一個項目。

```csharp
UO.RemoveRing();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫Unequip（「響鈴」）。 ConvertLayer 選擇數字層、橋。 Unequip請求轉移到背包。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ring"));
    UO.RemoveRing();
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 舊指令內部 Unequip (1/0) 的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，則請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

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
        UO.RemoveRing();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ring"));
        return null;
    }
}
```

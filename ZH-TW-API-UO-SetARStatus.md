[Українська](API-UO-SetARStatus) · [Русский](RU-API-UO-SetARStatus) · [English](EN-API-UO-SetARStatus) · [Deutsch](DE-API-UO-SetARStatus) · [Français](FR-API-UO-SetARStatus) · [Italiano](IT-API-UO-SetARStatus) · [Español](ES-API-UO-SetARStatus) · [繁體中文](ZH-TW-API-UO-SetARStatus) · [日本語](JA-API-UO-SetARStatus) · [한국어](KO-API-UO-SetARStatus)

# UO.SetARStatus

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetARStatus(object? arg0);
```

啟用或停用自動重新連線。

## 參數

- `Value` - 0 關閉；任何非零整數包括。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.SetAutoReconnect 更改自動重連設定。該值被解釋為啟用！ = 0；沒有立即登入/登出伺服器。
- 更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 啟用或停用自動重新連線。

```csharp
UO.SetARStatus(1);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.SetAutoReconnect 更改自動重連設定。該值被解釋為啟用！ = 0；沒有立即登入/登出伺服器。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetARStatus(0);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetARStatus(mode);
    }
}
```

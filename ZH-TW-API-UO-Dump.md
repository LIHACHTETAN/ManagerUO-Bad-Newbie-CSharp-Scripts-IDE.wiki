[Українська](API-UO-Dump) · [Русский](RU-API-UO-Dump) · [English](EN-API-UO-Dump) · [Deutsch](DE-API-UO-Dump) · [Français](FR-API-UO-Dump) · [Italiano](IT-API-UO-Dump) · [Español](ES-API-UO-Dump) · [繁體中文](ZH-TW-API-UO-Dump) · [日本語](JA-API-UO-Dump) · [한국어](KO-API-UO-Dump)

# UO.Dump

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

列印客戶端已知的物件的診斷快照。

## 參數

- `object` - 可選serial/連結。如果沒有參數，則使用bridge.LastTarget。

## 傳回值

void - 無回傳值。

## 行為

- 該訊息包含serial為0xXXXXXXXX、名稱、graphic/type、hue和X/Y/Z。這些欄位是從本機模型中讀取的；遺失的物件給予空名稱和空欄位。該命令不請求最新的伺服器屬性。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。最後一個目標的快照 - 直接腳本

**參數與執行流程：**

- 缺少參數意味著LastTarget。

```csharp
UO.Dump();
```

### 2。自拍-腳本功能

**參數與執行流程：**

- 所有欄位都特定於您自己的角色。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Dump("self");
    return null;
}
```

### 3。檢查物件的快照 - 腳本類

**參數與執行流程：**

- Exists 測試將缺少的模型與零字段的物件分開。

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

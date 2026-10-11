[Українська](API-UO-SetEasyUO) · [Русский](RU-API-UO-SetEasyUO) · [English](EN-API-UO-SetEasyUO) · [Deutsch](DE-API-UO-SetEasyUO) · [Français](FR-API-UO-SetEasyUO) · [Italiano](IT-API-UO-SetEasyUO) · [Español](ES-API-UO-SetEasyUO) · [繁體中文](ZH-TW-API-UO-SetEasyUO) · [日本語](JA-API-UO-SetEasyUO) · [한국어](KO-API-UO-SetEasyUO)

# UO.SetEasyUO

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetEasyUO(object? arg0, object? arg1);
```

將字串值寫入 Windows 登錄檔 EasyUO。

## 參數

- `number` — int 值編號，格式為double，不含 * 字首。
- `value` — 透過 ToString 發送文字；儲存為已傳送。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 在 Windows 上，開啟/建立具有寫入權限的 HKCU\Software\EasyUO，SetValue(decimalNumber,value,RegistryValueKind.string)。在其他作業系統上，它會顯示一則訊息但不會記錄它。
- 這是目前使用者註冊表中的外部永久條目，不是作用域全域運行時，也不是遊戲serial。此功能不會隱藏註冊表存取錯誤。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將字串值寫入 Windows 登錄檔 EasyUO。

```csharp
UO.SetEasyUO(9001, "manual-example");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 在 Windows 上，開啟/建立具有寫入權限的 HKCU\Software\EasyUO，SetValue(decimalNumber,value,RegistryValueKind.String)。在其他作業系統上，它會顯示一則訊息但不會記錄它。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是目前使用者註冊表中的外部永久條目，不是作用域全域運行時，也不是遊戲serial。此功能不會隱藏註冊表存取錯誤。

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

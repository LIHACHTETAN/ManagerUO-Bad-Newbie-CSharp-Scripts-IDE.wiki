[Українська](API-UO-ChangeProfile) · [Русский](RU-API-UO-ChangeProfile) · [English](EN-API-UO-ChangeProfile) · [Deutsch](DE-API-UO-ChangeProfile) · [Français](FR-API-UO-ChangeProfile) · [Italiano](IT-API-UO-ChangeProfile) · [Español](ES-API-UO-ChangeProfile) · [繁體中文](ZH-TW-API-UO-ChangeProfile) · [日本語](JA-API-UO-ChangeProfile) · [한국어](KO-API-UO-ChangeProfile)

# UO.ChangeProfile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.ChangeProfile(object? arg0);
```

會話斷開連線時變更下一個自客戶端連線的選定設定檔。

## 參數

- `ProfileName` — 由TryResolveProfileCharacter為所選分片解析的已儲存設定檔/角色名稱。空/未知名稱給出 -4。
- `Name` — 由TryResolveProfileCharacter為所選分片解析的已儲存設定檔/角色名稱。空/未知名稱給出 -4。

## 傳回值

int: 0 — 選擇已準備好； -2 — 經理會話或連接/遊戲世界處於活動狀態； -3 — 執行多個腳本； -4 - 不允許設定檔名稱/分片。

## 行為

- ChangeProfile 傳遞空碎片/字元； ExtChangeProfile 允許明確分片和字元。在管理器會話中，您需要在 ClassicUO Manager 中選擇另一個會話 - 正在執行的會話會儲存其設定檔。
- 如果成功，請儲存並卸載目前設定文件，更改LastServerName，儲存設定並指派下一個字元。連線本身不會啟動； Connect 是單獨呼叫的。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查故障碼-直接腳本

**參數與執行流程：**

- 使用實際儲存的設定檔名稱；負代碼描述失敗。

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

### 2。空名稱 - 腳本函數

**參數與執行流程：**

- 沒有其他違規的禁用獨立客戶端將返回 -4 作為空名稱。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

### 3。選擇成功後連線-腳本類

**參數與執行流程：**

- Connect僅在代碼0之後調用；伺服器回應尚未確認。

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
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

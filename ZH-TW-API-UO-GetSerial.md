[Українська](API-UO-GetSerial) · [Русский](RU-API-UO-GetSerial) · [English](EN-API-UO-GetSerial) · [Deutsch](DE-API-UO-GetSerial) · [Français](FR-API-UO-GetSerial) · [Italiano](IT-API-UO-GetSerial) · [Español](ES-API-UO-GetSerial) · [繁體中文](ZH-TW-API-UO-GetSerial) · [日本語](JA-API-UO-GetSerial) · [한국어](KO-API-UO-GetSerial)

# UO.GetSerial

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

將物件名稱解析為其 serial 並將 serial 格式化為十六進位字串。

## 參數

- `id` - 可選字串：標準別名、名稱 AddObject 或數字文字（十進位/十六進位）。如果沒有參數，則使用目前字元的 serial。

## 傳回值

「0x40001234」形式的string是一個唯一的serial/ID對象，0x後的八個十六進位數字。未解析的名稱為“0x00000000”。這不是type。即使沒有載入此類對象，數位文字也會被格式化； GetSerial 本身並不檢查Exists。

## 行為

- 別名是從目前的腳本/客戶端狀態讀取。如果別名隨後指向不同的對象，則已儲存的字串serial不會自動變更。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。取得你的角色的ID - 直接腳本

**參數與執行流程：**

- 沒有參數，選擇self。
- serial — 十六進位字串。值0x00000000表示沒有serial字元。

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

### 2。安全使用所選姓氏 - 腳本功能

**參數與執行流程：**

- id="lasttarget" 解析為 serial 最後一個目標。
- Exists 檢查物件是否存在，GetName 讀取客戶端已知的名稱。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。比較數字表示形式 - 腳本類

**參數與執行流程：**

- id 是一個帶有十進制serial1073746484的字串。
- 結果0x40001234顯示格式。這是一個數字的例子，它不會創造一個對象，也不保證它的存在。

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

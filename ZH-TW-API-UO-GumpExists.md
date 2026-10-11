[Українська](API-UO-GumpExists) · [Русский](RU-API-UO-GumpExists) · [English](EN-API-UO-GumpExists) · [Deutsch](DE-API-UO-GumpExists) · [Français](FR-API-UO-GumpExists) · [Italiano](IT-API-UO-GumpExists) · [Español](ES-API-UO-GumpExists) · [繁體中文](ZH-TW-API-UO-GumpExists) · [日本語](JA-API-UO-GumpExists) · [한국어](KO-API-UO-GumpExists)

# UO.GumpExists

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GumpExists(object? arg0);
int UO.GumpExists(object? arg0, object? arg1);
```

使用一個選擇器或精確的一對 serial/GumpID 檢查伺服器 Gump 是否存在。

## 參數

- `id` — 單一參數形式：數字 serial、GumpID 或 0 的索引。 -1這裡不選擇最後一個gump。
- `firstId` — 雙參數形式：數字 32 位元 serial，包含具有最高有效位元的負 int。
- `secondId` — 雙參數形式：精確的 32 位元 GumpID。 0 是精確數字，而不是通配符。只有-1切換回firstId的單一參數檢查，如serial/GumpID/index。

## 傳回值

int - 1，如果對應的視窗現在存在； 0 否則。不返回索引、serial或匹配數。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 該檢查不選擇視窗也不保留它。 ID對作為一個整體進行檢查； ID 具有最高有效位元不會禁用濾波器。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查已知的ID - 直接腳本

**參數與執行流程：**

- 0x87654321 — 所需的 GumpID 或 serial。一個參數不區分這些空間ID。

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

### 2。檢查精確對 - 腳本函數

**參數與執行流程：**

- 第一個數字是serial，第二個數字是GumpID。有符號的 int 中兩者都是負數，但比較保留了所有 32 位。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。檢查已儲存的識別碼 - 腳本類

**參數與執行流程：**

- info[0]/info[1]屬於同一圖像。存在=1表示該對現在存在；重新開啟具有相同對的視窗與先前的視窗沒有什麼不同。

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

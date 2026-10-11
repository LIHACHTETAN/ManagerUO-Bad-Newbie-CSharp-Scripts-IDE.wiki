[Українська](API-UO-GetMultiAllParts) · [Русский](RU-API-UO-GetMultiAllParts) · [English](EN-API-UO-GetMultiAllParts) · [Deutsch](DE-API-UO-GetMultiAllParts) · [Français](FR-API-UO-GetMultiAllParts) · [Italiano](IT-API-UO-GetMultiAllParts) · [Español](ES-API-UO-GetMultiAllParts) · [繁體中文](ZH-TW-API-UO-GetMultiAllParts) · [日本語](JA-API-UO-GetMultiAllParts) · [한국어](KO-API-UO-GetMultiAllParts)

# UO.GetMultiAllParts

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetMultiAllParts(object? arg0);
```

讀取一棟房屋的某個組成部分的記錄。

## 參數

- `MultiID` — Serial/ID 具體對象： int、十進制/十六進位字串或已建立的別名 self, backpack, lasttarget, lastobject 或姓名 AddObject。這不是 graphic/type。一定有 ID 忙碌的房子在 HouseManager.

## 傳回值

Array<Array<int>>。每行包含 9 字段： [0] graphic/type 成分， [1] hue, [2] 世界 X, [3] 世界 Y, [4] 世界 Z, [5] multiOffsetX - 抵消 X 來自多個， [6] multiOffsetY - 抵消 Y, [7] multiOffsetZ - 抵消 Z, [8] multiSerial — serial 房屋。沒有元件 - 空數組。圖形不是 ID;各個靜態元件在這裡沒有自己的 serial.

## 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- 陣列 - 索引從 0 開始的陣列。保存在var，訪問前檢查ArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查Exists(serial)。
- 傳回已知的、未刪除的組件HouseManager。單獨的靜態地圖和土地不包含在此列表中。行是一個快照；不承諾固定順序或 Z 排序。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。計數組件 - 直接腳本

**參數與執行流程：**

- 首先，選擇一個有負載的房子。
- 長度是組件的數量，而不是組件的高度或房屋的數量。

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。讀取graphic和第一個組件的位置 - 腳本函數

**參數與執行流程：**

- parts[0] 是数组的第一行。她的[0] - type，[2]/[3]/[4] - 世界X/Y/Z。
- 索引 [5]/[6]/[7] 包含相對偏移量。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var houses = UO.GetMultis();
    if (Truth(ArrayLength(houses) == 0))
    {
        return null;
    }

    var parts = UO.GetMultiAllParts(houses[0]);
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。遍歷元件和輸出擁有者 - 腳本類

**參數與執行流程：**

- [8]是serial在家，[7]是Z組件的偏移量。
- 不要將部分[0]傳遞給在家中期望serial的命令：那是單獨組件的graphic。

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
        var houses = UO.GetMultis();
        if (Truth(ArrayLength(houses) == 0))
        {
            return null;
        }

        var parts = UO.GetMultiAllParts(houses[0]);
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

[Українська](API-UO-GetContent) · [Русский](RU-API-UO-GetContent) · [English](EN-API-UO-GetContent) · [Deutsch](DE-API-UO-GetContent) · [Français](FR-API-UO-GetContent) · [Italiano](IT-API-UO-GetContent) · [Español](ES-API-UO-GetContent) · [繁體中文](ZH-TW-API-UO-GetContent) · [日本語](JA-API-UO-GetContent) · [한국어](KO-API-UO-GetContent)

# UO.GetContent

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetContent(object? arg0);
```

直接讀取地面上貨櫃或裝載物品的內容。

## 參數

- `ID` — Serial/ID 具體對象： int、十進制/十六進位字串或已建立的別名 self, backpack, lasttarget, lastobject 或姓名 AddObject。這不是 graphic/type。條款 my/backpack 選擇背包。僅明確 0, "0“ 或者 ”ground「選擇土地。別名未知，背包遺失，負面 ID 或不適當的值類型會導致空數組。

## 傳回值

每個直接子級的陣列 <int> - serial。對於ground/0 - 容器外的物品；考慮正常接地標記 0 和 0xFFFFFFFF。如果沒有條目，則傳回空數組。此清單包含 ID，而非 type，且沒有圖層。

## 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- 陣列 - 索引從 0 開始的陣列。保存在var，訪問前檢查ArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查Exists(serial)。
- 沒有嵌套袋的遞歸遍歷、距離排序、Ignore或FindDistance/FindVertical過濾器。常規的FindType快照保持不變。
- 未打開的箱子可能看起來是空的：沒有收到資料並不能證明伺服器是空的。首先使用打開的容器並等待其內容物。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。取得清單大小 - 直接腳本

**參數與執行流程：**

- ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
- 長度 - 記錄數/ID。這不是堆疊中的金額數量。空列表給出0。

```csharp
var items = UO.GetContent("backpack");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。遍歷所有找到的ID——腳本函數

**參數與執行流程：**

- ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
- items[i] — 數字 serial。十六進制僅用於輸出。循環不存取最後一個索引。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetContent("backpack");
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。讀取前檢查第一筆記錄 - 腳本類

**參數與執行流程：**

- ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
- 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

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
        var items = UO.GetContent("backpack");
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。取得所有下載的土地項目 - 直接腳本

**參數與執行流程：**

- ID="ground" 明確選擇地面。 NPC/players 不包含在此清單中。
- 這裡的搜尋半徑不限於FindDistance。對於過濾器type和距離，有GetWorldItems（type，顏色，距離）。

```csharp
var groundItems = UO.GetContent("ground");
UO.Print(Convert.ToString(ArrayLength(groundItems)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

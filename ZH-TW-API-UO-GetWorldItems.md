[Українська](API-UO-GetWorldItems) · [Русский](RU-API-UO-GetWorldItems) · [English](EN-API-UO-GetWorldItems) · [Deutsch](DE-API-UO-GetWorldItems) · [Français](FR-API-UO-GetWorldItems) · [Italiano](IT-API-UO-GetWorldItems) · [Español](ES-API-UO-GetWorldItems) · [繁體中文](ZH-TW-API-UO-GetWorldItems) · [日本語](JA-API-UO-GetWorldItems) · [한국어](KO-API-UO-GetWorldItems)

# UO.GetWorldItems

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

返回世界專案或選定容器的陣列ID。

## 參數

- `type` - 濾波形式的第一個參數：graphic/type、-1 或 0xFFFF - 任意。這不是serial。如果沒有所有參數，則使用不含過濾的單獨形式。
- `color`——色調；預設 - 1，任何顏色。 0xFFFF 也接受任何 hue。
- `distance` — 單元格中沿 X/Y 的半徑。負值或缺失使用 FindDistance；0表示同一個單元格。對於容器，檢查到容器的距離，而不是其內部 X/Y。
- `container` - 預設接地。 ground、數字0/1及其字串皆已研磨。 backpack、my和數字-1是背包的直接內容。容器的序號/十六進位字串/別名 - 其直接內容； self 選擇父級為角色的項目。未知的名字和丟失的背包給了一個空數組，而不是土地。
- `nearest` — 預設false。 true 依距離排序，然後按數字 serial 排序。對於一個容器，所有結果的距離是相同的。
- `maxZ` — 相對於 self 的允許高度差。負值或缺失使用 FindVertical；0 要求高度相同。在容器中，取容器本身的高度。

## 傳回值

陣列<int> - serial/ID 項目，而非 type、座標或金額。沒有匹配項的空數組。 GetWorldItems() 返回容器外所有已加載的項目，不帶 Ignore/範圍/高度； GetWorldItems(type,...) 使用列出的過濾器和Ignore。 NPC/玩家不以任何形式包含在內。

## 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- 陣列 - 索引從 0 開始的陣列。保存在var，訪問前檢查ArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查Exists(serial)。
- 照片FindItem/FindCount/GetFoundItems不變。團隊不會打開容器或檢查封閉的袋子。
- 要停用限制，-1 是不夠的：這是目前設定的選擇，而不是無限半徑。為所有加載的土地項目指定所需的非負距離/maxZ或使用不帶參數的形式。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。計算所有加載的土地項目 - 直接腳本

**參數與執行流程：**

- 無參數：無過濾器的特殊形式。
- 結果並不意味著所有地圖或伺服器項目。 Ignore 在這裡不適用。

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。尋找最近的所需類型和顏色的堆疊 - 腳本函數

**參數與執行流程：**

- type=0x0EED — 金色，顏色=-1 - 任何;距離=5, container=ground, nearest=true, maxZ=3.
- 第一個條目是最接近匹配的不可忽略的項目；距離不會檢查牆壁或攜帶可及性。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。直接統計背包內容-腳本類

**參數與執行流程：**

- 任type/顏色；my選擇背包。距離20和差值Z255是指容器。 false 保留原始順序。
- 計算的是直接物品，而不是堆疊中的單位，也不是嵌套袋中的內容​​。如果沒有背包，則傳回一個空數組。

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

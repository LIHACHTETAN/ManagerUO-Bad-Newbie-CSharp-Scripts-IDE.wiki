[Українська](API-UO-DropItem) · [Русский](RU-API-UO-DropItem) · [English](EN-API-UO-DropItem) · [Deutsch](DE-API-UO-DropItem) · [Français](FR-API-UO-DropItem) · [Italiano](IT-API-UO-DropItem) · [Español](ES-API-UO-DropItem) · [繁體中文](ZH-TW-API-UO-DropItem) · [日本語](JA-API-UO-DropItem) · [한국어](KO-API-UO-DropItem)

# UO.DropItem

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

重置之前在同一運行時間內透過 Drag/DragItem 成功拾取的項目。

## 參數

- `MoveIntoID` — 序列目標、backpack 或設定名稱 AddObject。數字0代表地球。使用backpack而不是self：這個低階參數將self解析為角色的serial。
- `X` — 對於容器 — 放置在口香糖內（自動 -1/65535）；為了地球-世界X。
- `Y` — 對於容器 — 放置在口香糖內（自動 -1/65535）；為了地球-世界Y。
- `Z`－重設高度；容器中通常是0，在地面上實際點是Z。

## 傳回值

int 1 - 重置已發送，遊標標記為 Dropped；0 - DragItem 不成功，遊標已更改/不可訪問或分配無效。元資料object？相容性不會改變這個結果。這不是一個數量或serial。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 所有四個參數都是必需的。此選項不會重新取得該項目；Drop 和 MoveItem 執行完整的結轉serial。
- 檢查是否是該運轉時所儲存的項目。他人拿取或用手拿取的物品不應意外掉落。
- 發送後，捕獲記憶體被清除。設定 GrabDelay 會為腳本流程新增暫停。返回後伺服器可能會發生故障。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。自動背包空間-直接腳本

**參數與執行流程：**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- 釋放前會驗證成功捕獲。

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。箱子內的空間 - 腳本函數

**參數與執行流程：**

- 胸部透過AddObject指定。 X=60/Y=70 — 阿甘的座標。
- amount=10 指的是 Drag，DropItem 沒有自己的 amount。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。放置在角色下方的地面上 - 場景類

**參數與執行流程：**

- MoveIntoID=0 明確選擇土地。
- X/Y/Z 是世界點，而不是容器的座標。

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

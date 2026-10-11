[Українська](API-UO-MoveItem) · [Русский](RU-API-UO-MoveItem) · [English](EN-API-UO-MoveItem) · [Deutsch](DE-API-UO-MoveItem) · [Français](FR-API-UO-MoveItem) · [Italiano](IT-API-UO-MoveItem) · [Español](ES-API-UO-MoveItem) · [繁體中文](ZH-TW-API-UO-MoveItem) · [日本語](JA-API-UO-MoveItem) · [한국어](KO-API-UO-MoveItem)

# UO.MoveItem

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.MoveItem(object? arg0);
int UO.MoveItem(object? arg0, object? arg1);
int UO.MoveItem(object? arg0, object? arg1, object? arg2);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

透過serial運送一件特定的物品/堆疊：捕獲並丟進容器或地面上。

## 參數

- `id` — 特定項目/字元的序列：數字、十六進位/十進位字串、 self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `item` — 特定項目/字元的序列：數字、十六進位/十進位字串、 self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `amount` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制MassMove的不是堆疊的數量。預設為0。
- `targetContainer` — 容器的序號或集名稱AddObject； backpack/self/my 選擇背包，receiving/catchbag - SetCatchBag，以及不帶背包的情況。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus 在解析到正確的容器時有效。 ground或0明確選擇土地； -1—相同的背包選擇器。未知或未指定的名稱會在捕獲項目之前導致錯誤。如果沒有目的地參數，則使用背包。
- `container` — 容器的序號或集名稱AddObject； backpack/self/my 選擇背包，receiving/catchbag - SetCatchBag，以及不帶背包的情況。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus 在解析到正確的容器時有效。 ground或0明確選擇土地； -1—相同的背包選擇器。未知或未指定的名稱會在捕獲項目之前導致錯誤。如果沒有目的地參數，則使用背包。
- `x` — 带有容器 — X 在口中，默认 65535（自动）。當在地面上時 - 世界 X，預設角色 X。
- `y` — 阿甘或世界 Y 中的 Y；對於貨櫃，預設為 65535；對於陸地，預設為 Y 字元。
- `z` — 高度，預設為容器中的0 或地面上角色的 Z 高度。
- `timeout` — 第七個參數：最長等待時間（以毫秒為單位），預設為1000；負值相當於0。僅與第八個waitConfirmation=true 一起使用。
- `waitConfirmation` — 第八個參數： true/1 包含對世界中觀察到的變化的期望； false/0（預設）回饋發送請求的結果。

## 傳回值

int 1—客戶端接受捕獲並重設請求； 0—請求無法完成。當 waitConfirmation=true 時，還需要容器/座標發生可觀察的變化或原始堆疊的減少。這不是新堆疊的serial，也不是傳輸的項目數。伺服器可能會拒絕操作。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 支援從 1 到 8 的所有參數長度。給定 x，您可以省略 y/z：所描述的預設值用於它們。
- 已知的目標名稱在捕獲之前已解析。對於地面，明確使用ground/0；名稱中的拼字錯誤不應將物品扔到地板上。
- 該物品可以放在箱子、袋子或背包中：ground將目的地設置在地面上，無論原始容器是什麼。第一個參數指定物品本身的serial，而不是箱子或type。球隊自行鏟斷；無需先用滑鼠抓取該項目。
- 當DropCheckCoord打開時，超過兩個單元的傾倒到地面將被拒絕。伺服器還檢查空間的可用性。 X/Y 是地圖單元，而不是圖形像素； Z——所選曲面的高度，包括負值。對於容器來說，X/Y 仍然表示其口內的位置。
- 等待確認使用客戶端世界的狀態：對於部分堆疊 - 數量減少，對於整體 - 一個容器，對於地面另一個 X/Y/Z。在容器內，阿甘的確切位置並沒有被這個期望所證實；堆疊消失/合併會使驗證變得複雜。
- 這不是對單獨交易ID的確認。如果該物品已經在同一個容器中，則匹配該容器並不能證明阿甘中的新移動。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。背包裡的整個物品都是直接腳本

**參數與執行流程：**

- 戰利品 - 名稱AddObject；金額缺失且等於0，目的地是背包。
- 傳輸一個項目/堆疊，而不是給定類型的所有項目。

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### 2。將部分堆疊到特定寶箱位置 - 腳本函數

**參數與執行流程：**

- amount=10 一堆單位，chest 是容器名稱，gump 內 x/y=60/70，z=0。
- 此數量不具有MassMove採用的「十堆」值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

### 3。角色下方的土地是一個場景類

**參數與執行流程：**

- ground 明確選擇ground；缺少的 X/Y/Z 取自角色。
- 對於另一個點，傳遞它的世界座標，同時考慮範圍和DropCheckCoord。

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

### 4。从胸部到角色旁边的地面 - 直接脚本

**參數與執行流程：**

- ground_item - 將所選項目的serial保存在打開的箱子中。原始箱子不作為單獨的參數傳遞。 amount=0 佔用整個堆疊；例如，10將佔用該堆疊的最多十個單位。
- ground 明確選擇地面。 x/y - 距字元 X 方向一格的單元格的絕對座標； z 取自角色，如果相鄰表面處於相同高度，則適用。在樓梯、桌子或其他地板上，設定所需表面的實際 Z 值。
- send=1表示客戶端發送請求；如果沒有第八個參數，則不需要伺服器確認。值0表示請求失敗。這是數字標誌int1/0：檢查已發送！ =0或已發送==0；與bool的比較無效。
- 要直接在腳上重置，UO.MoveItem('ground_item', 0, 'ground')就足夠了：所有三個座標都將從角色中獲取。要將其放置在箱子內，請指定 serial/箱子的名稱及其口的座標，而不是ground。

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5。请求可观察确认 - 脚本函数

**參數與執行流程：**

- 使用 timeout=1500 ms，因為 waitConfirmation=true。 x/y=-1 — 自動放置。
- 0 可能表示已發送的請求逾時。切勿盲目重複轉帳；請先檢查該物品的當前狀況。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

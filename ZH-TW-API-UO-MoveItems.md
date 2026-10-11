[Українська](API-UO-MoveItems) · [Русский](RU-API-UO-MoveItems) · [English](EN-API-UO-MoveItems) · [Deutsch](DE-API-UO-MoveItems) · [Français](FR-API-UO-MoveItems) · [Italiano](IT-API-UO-MoveItems) · [Español](ES-API-UO-MoveItems) · [繁體中文](ZH-TW-API-UO-MoveItems) · [日本語](JA-API-UO-MoveItems) · [한국어](KO-API-UO-MoveItems)

# UO.MoveItems

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

將所有合適的物品直接從一個容器轉移到另一個容器或轉移到地面。透過graphic和hue選擇項目；每個堆疊都被完全傳輸。這是攜帶東西，而不是角色行走或MassMove的交互激活。

## 參數

- `Container` — 來源容器的序號，例如 backpack、「backpack」、名稱 AddObject 或十六進位-ID。內容必須已下載。 0 不是有效來源； ground 不選擇角色周圍的東西。對於背包，請使用backpack而不是self。
- `ItemsType` - 圖形物品，例如0x0EED - 金。不是ID事物，也不是mobile身體。負數或 0xFFFF - 所有型別。不接受數組/類型遮罩。
- `ItemsColor` — 色調事物。 -1（或其他負數）和0xFFFF - 任意； 0 - 僅hue 0。不是serial，也不是惡名。
- `MoveIntoID` — 目標容器或物件別名的序號。對於您的背包 - backpack。對於陸地 - 數字0（也有ground/“ground”/UO.Ground()）。來源和目的地必須不同。 -1 不是此指令中backpack 的縮寫。 Self - serial mobile 而不是自動更換他的背包。
- `X` — 對於非零容器，其 Gump 內部的位置； -1,-1將放置位置留給伺服器。在地面上 - 世界座標0..65535，兩者都是必需的且非負的。不是遊戲世界的螢幕像素，也不是路線的終點。
- `Y` — 對於非零容器，其 Gump 內部的位置； -1,-1將放置位置留給伺服器。在地面上 - 世界座標0..65535，兩者都是必需的且非負的。不是遊戲世界的螢幕像素，也不是路線的終點。
- `Z` — 世界平鋪在地面上時的高度；使用站點的實際海拔高度（協議範圍 -128..127）。在容器範例中，指示0。這不是設備層索引。
- `DelayMS` — 接受的請求之間的延遲（以毫秒為單位）。實際上，max(GrabDelay, max(0, DelayMS));最後一次傳輸發送後還有一段等待時間。 350並不代表350項目，且不保證在350毫秒內確認。

## 傳回值

註冊object？如果至少有一個轉帳請求被接受，實際上回傳int1/true，否則回傳0/false。這不是一些項目，也不是所有比賽都會被結轉的保證。待伺服器回應後查看內容。緊急取消會中止程序，且不需要返回false。

## 行為

- 所有八個參數都是必需的。原始容器的直接子級列表被建立一次；不存在遞歸遍歷。一旦某個包被包含在清單中，它就會作為一件物品與其內容一起移動，而不是被拆包。
- 取得每場比賽的整個當前堆疊。此指令不設定項目或單位數量的限制；對於此類場景，請參閱[UO.MassMove](ZH-TW-API-UO-MassMove)。 Ignore 不用作此範例的附加過濾器。
- 在執行每個操作之前，它會重新檢查該項目是否仍在原始容器中。禁止在自身/後代中嵌套容器以及該項目不可用可能會導致跳過。佇列不是交易：已提交的操作不會回滾。
- 當來源=0時，相同的來源/目的地或負值X/Y回傳0並報告錯誤。伺服器決定分辨率、範圍、容量和最終結果。請勿同時對吊起的物品進行其他操作。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。從選定的箱子中收集黃金到背包中 - 直接腳本

**參數與執行流程：**

- 0x0EED - type 金； -1 至 ItemsColor - 任何 hue。 backpack之後的-1、-1是在牙齦中的自動位置，而不是地面。 350 ms - 考慮GrabDelay 的情況下所需的最小延遲。所有直疊的金子都被完整拿走。

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。將繃帶放置在胸口指定位置 - 腳本函數

**參數與執行流程：**

- 0x0E21 - 繃帶，不是人體。 backpack是源，目的地是寶箱的serial。所有比賽均指向一分30,40；伺服器可以合併堆疊或調整位置。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。將所選type的所有直疊並排放置在地面上 - 場景類

**參數與執行流程：**

- itemType指定類型，而非數量；它的所有直疊都裝在背包中。 X+1/Y/Z 是相同高度的相鄰點的範例：對於斜坡/牆壁，選擇正確的座標。世界模式需要0分配。 true 僅表示已接受請求，而不是釋放背包。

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

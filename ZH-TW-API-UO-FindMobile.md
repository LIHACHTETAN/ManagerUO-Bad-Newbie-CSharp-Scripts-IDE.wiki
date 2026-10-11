[Українська](API-UO-FindMobile) · [Русский](RU-API-UO-FindMobile) · [English](EN-API-UO-FindMobile) · [Deutsch](DE-API-UO-FindMobile) · [Français](FR-API-UO-FindMobile) · [Italiano](IT-API-UO-FindMobile) · [Español](ES-API-UO-FindMobile) · [繁體中文](ZH-TW-API-UO-FindMobile) · [日本語](JA-API-UO-FindMobile) · [한국어](KO-API-UO-FindMobile)

# UO.FindMobile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

使用聯合字串過濾器尋找一個最接近的載入角色/生物。球員本人被排除在外。

## 參數

- `stateFilter` — 通常全部/活著/死亡；選修的。實作中的所有參數都是過濾字串，因此可以在一個參數中組合多個單字。
- `rangeFilter` - 通常為全部/近（0..4）/中（5..9）/遠（從10到總半徑）。此位置不接受數字半徑；總體限制透過UO.FindDistance(value)變化。
- `verticalFilter` - 全部/上方/下方。上方：candidate.Z > self.Z，下方：candidate.Z < self.Z。這不是下限或 Z 數值公差。
- `directionOrKind` — 具有四個參數的形式的第四個位置：全部、北/南/東/西或人類/NPC/生物。可以是複合字串。
- `directionFilter` — 具有五個參數的形式的第四個位置：全部或比較 X/Y 北/南/東/西。這是相對於self的位置，而不是視圖的方向。
- `kindFilter` - 第五位置：所有/人類/NPC/生物。人類包括男性和女性身體：0x0190 - 男性人類，0x0191 - 女性人類，以及標準的精靈/石像鬼和鬼魂身體。完整列表：人類。 npc - IsNpc 和人類；暴民 - IsNpc 而非人類。不接受「怪物」和「女性」等字眼。

## 傳回值

int：mobile 中的一個serial，或0（如果沒有匹配項）。它不是一個數量，不是一個數組，不是type也不是bool。 Checkfound!=0表示結果存在；比較發現 == true 在 C# 中無效：int 無法與 bool 比較。

## 行為

- 適用於 UO.FindMobile：0 到 5 參數。缺少的尾部參數就是全部。每個參數可以包含一個單字或多個單詞，以空格、製表符、逗號、分號、| 分隔。或+。所有條件透過AND組合；符號|這裡的意思不是OR。
- 搜尋僅查看下載的手機，排除 self 並將距離限制為 max(1, UO.FindDistance())。根據規則max(abs(dx),abs(dy))測量距離；對角線的正方形算 1。對於移動物體，距離可以考慮步數隊列，X/Y/Z比較讀取目前座標。
- 從合適的中選擇最接近的；等距離時 - 較小的serial。傳回 int serial 或 0 而非 true/false、計數或陣列。
- UO.FindMobile 不改變 FindItem/FindCount/GetFoundItems，不適用 Ignore 和 UO.FindVertical，且不檢查能見度、通過性或視線。它不會移動、定位或載入遠端物件。
- 數字半徑/Z/方向、單字 Monster、東北、西北、東南、西南不是過濾器。檢查候選詞時，未知單字會導致錯誤；若無候選人，本節可不執行。對於對角線區域，結合東北等；對於數值驗證，請使用找到的物件的屬性或UO.GetMobiles()。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。搜尋並檢查結果-直接腳本

**參數與執行流程：**

- 通過全部、全部、上方：物件的高度嚴格大於角色的 Z。等於 Z 不合適。
- 0 在讀取屬性之前處理。 Print 顯示ID、姓名和身高；沒有觸發任何遊戲動作。

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。條件與時間半徑的組合 - 腳本函數

**參數與執行流程：**

- 18－外在極限；活著的、附近的、所有的、所有的，暴徒設定了合作條件。近的範圍仍是4，中的範圍是5..9，遠的範圍是10。
- 最後在正常完成或處理錯誤時傳回先前的半徑。該腳本不會擴展世界載入。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。复合过滤器的完整功能 - 脚本类

**參數與執行流程：**

- 字串“north east”被傳遞給助手。這些是一個請求的多個條件，而不是針對不同目標的連續搜尋。
- FindAndDescribe 被完整聲明。它返回ID/0，而不更改目標或角色。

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。找到該生物並分別檢查確切的距離 - 直接腳本

**參數與執行流程：**

- live/all/all/all/mob - 五個支援的位置。在獲得最接近的結果後檢查距離2。
- 這樣的腳本不會檢查生物的路徑，也不會開始移動。

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

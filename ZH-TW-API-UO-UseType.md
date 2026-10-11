[Українська](API-UO-UseType) · [Русский](RU-API-UO-UseType) · [English](EN-API-UO-UseType) · [Deutsch](DE-API-UO-UseType) · [Français](FR-API-UO-UseType) · [Italiano](IT-API-UO-UseType) · [Español](ES-API-UO-UseType) · [繁體中文](ZH-TW-API-UO-UseType) · [日本語](JA-API-UO-UseType) · [한국어](KO-API-UO-UseType)

# UO.UseType

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.UseType(object? arg0);
int UO.UseType(object? arg0, object? arg1);
int UO.UseType(object? arg0, object? arg1, object? arg2);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

找到所需的graphic/type中的一項並應用它。例如，喝背包中的藥水、打開附近的背包或使用選定容器中的物品。該指令不會搜尋或移動角色。如果某個項目需要範圍，則必須單獨準備目標。

## 參數

- `type` — 項目的圖形：數字或十六進位字串；例如，0x0F0C是一種治療藥水，0x0E75是一個背包。這不是 serial 或 body 字元。負數或0xFFFF允許任何type；對於有意義的行動，準確的graphic更好。
- `ObjType` — 項目的圖形：數字或十六進位字串；例如，0x0F0C是一種治療藥水，0x0E75是一個背包。這不是 serial 或 body 字元。負數或0xFFFF允許任何type；對於有意義的行動，準確的graphic更好。
- `color` — 項目的色調，預設 - 1（任意）。任何負數或0xFFFF都會刪除過濾器； 0 選擇未繪製的項目。不是惡名，也不是文字的顏色。
- `Color` — 項目的色調，預設 - 1（任意）。任何負數或0xFFFF都會刪除過濾器； 0 選擇未繪製的項目。不是惡名，也不是文字的顏色。
- `container` — 預設 -1：你的背包和裝載的子容器。 「my」的意思是一樣的。 「backpack」或容器明確的serial指定遞歸遍歷的根。 ground/「ground」/UO.Ground()，數字0/1僅表示世界的物體。 Self 不是 backpack 的同義詞；使用明確的背包。未知/空物件別名可以解析為背包：首先使用Exists檢查傳輸的容器。
- `distance` — 最大幾何 X/Y 範圍，而非路徑長度。預設或負參數是FindDistance。 0表示同一個單元格。對於容器中的物品，客戶會考慮與所有者的距離。
- `nearest` — 預設true：選擇最接近的，如果相等，則選擇較小的serial。 false：首次在不排序的遍歷中找到。不是項目數量或運作模式。
- `maxZ` — 世界高度 Z 與角色的最大絕對差。預設或負參數是FindVertical。 0 需要相同的Z。對於袋子中的物品，使用外容器離地面的高度或主人角色的高度；內部 Gump 座標不被視為世界座標。這是高度過濾器，而不是步行性或視線檢查。

## 傳回值

int - 呼叫UseObject的項目的serial； 0 如果沒有匹配項。還用ReturnKindobject註冊？實際上返回一個數字。這不是 true/false 或伺服器的使用確認：檢查used != 0 而不是used == true。需要單獨檢查狀態、內容或日誌才能使效果成功。

## 行為

- 從1到6爭論。要設定範圍，也要指定顏色和容器。若要指定 maxZ，請完成所有六個位置。数组type，掩模通过|此命令不接受其他目标。
- 常規形式使用int/string，擴展形式使用CompactUseType：僅項目、Ignore、距離和高度；容器會遞歸地遍歷已加載的內容。裝載容器不會自動開啟。 FindItem/FindCount/GetFoundItems 未由此分支更新。
- 每次呼叫都會計算一次共享所有者和容器的高度，以避免對每個堆疊重複遍歷。圓形或過深的容器鏈（128 未找到根的連結）不用作高度匹配。
- 維護了兩個object？的通用相容註冊：它將呼叫路由到網橋。 UseType使用背包上的FindType，更新Find*並選擇第一個結果。對於可預測的緊湊形式，請使用 int/string 而不是不適當值類型的隱式轉換。
- UseObject 發送施法動作，但該指令不會等待目標、治療、飲酒、開啟視窗或伺服器故障。搜尋範圍不擴展伺服器允許的使用範圍。
- 如果沒有匹配，緊湊形式將列印訊息並返回0。如果沒有角色/聯繫，則結果不應被視為允許採取行動。對於精確的ID，請使用[UO.UseObject](ZH-TW-API-UO-UseObject)。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。使用背包中的治療藥水 - 直接腳本

**參數與執行流程：**

- 0x0F0C 是標準類型治療藥水的一個例子。伺服器可能會因字元條件、延遲或其自身規則而拒絕該操作。顏色和範圍未單獨指定：套用預設值。

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
{
    return null;
}
var used = UO.UseType(0x0F0C);
if (Truth(used == 0))
{
    UO.Print("No matching healing potion in the loaded backpack");
}
else
{
    UO.Print("Potion use requested; check health and the game message");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。打開地面上兩個單元格內最近的背包 - 腳本函數

**參數與執行流程：**

- 0x0E75 — type 背包，-1 — 任何 hue，ground — 世界上的物体。 2 - 单元格X/Y，true - 最接近，4 - 差异Z。返回包 — ID。內容的存取由伺服器決定；團隊沒有拿起背包。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.UseType(0x0E75, -1, "ground", 2, true, 4);
    if (Truth(bag != 0))
    {
        UO.AddObject("nearby_bag", bag);
    }
    else
    {
        UO.Print("No suitable ground backpack within the selected bounds");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。使用預選容器中的項目 - 場景類

**參數與執行流程：**

- itemType — graphic 事物，源 — 單獨的 serial 容器。助手回傳 serial/0 與 UseType 相同。即使找到的項目也可能被伺服器禁止從其他人或遠端容器中使用。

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
        var source = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return null;
        }

        UO.AddObject("supply", source);
        var used = UseFromNamedSupply(0x0F0C);
        if (Truth(used == 0))
        {
            UO.Print("Supply item was not found with these filters");
        }

        return null;
    }

    dynamic UseFromNamedSupply(dynamic itemType)
    {
        var source = Asc(UO.GetSerial("supply"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return 0;
        }

        return UO.UseType(itemType, 0, source, 2, false, 16);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

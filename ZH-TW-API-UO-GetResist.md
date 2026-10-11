[Українська](API-UO-GetResist) · [Русский](RU-API-UO-GetResist) · [English](EN-API-UO-GetResist) · [Deutsch](DE-API-UO-GetResist) · [Français](FR-API-UO-GetResist) · [Italiano](IT-API-UO-GetResist) · [Español](ES-API-UO-GetResist) · [繁體中文](ZH-TW-API-UO-GetResist) · [日本語](JA-API-UO-GetResist) · [한국어](KO-API-UO-GetResist)

# UO.GetResist

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetResist(object? arg0);
```

使用數字或字串選擇器讀取角色的阻力之一。

## 參數

- `resistance` — 需要電阻。數字：0=物理，1=火，2=寒冷，3=毒，4=能量。線：物理/物理/裝甲，火，冷，毒，能量。大小寫和尾隨空格將被忽略。沒有serial、type、hue、視線或第二個參數。

## 傳回值

int 是簽章狀態值，客戶端模型中的 -32768..32767。負值被保留。 0可以是真正的抵抗，缺乏數據或失踪/被毀壞的玩家；對於未知選擇器，GetResist 還給出 0。這不是bool、ID、技能或阻力極限。 1表示一分，不是成功。

## 行為

- GetResistance首先區分值類型：字串「1」和「0」是未知名稱，給出0且不是數字選擇器。非字串 double 將分數丟棄為零：1.9 -> fire，-0.9 -> 物理。 true=1選擇火，false=0選擇物理；陣列/null也轉換為0。使用顯式整數或有效名稱。不允許使用名稱 AddObject。
- GetResistance 剛好選擇一個橋接欄位。未知數字/名稱給出 int 0 而不讀取該欄位。此指令不會自動刪除五個值，也不會更改電阻。
- PhysicalResistance - 伺服器護甲/狀態列：經典伺服器可以傳送護甲等級，有抗性的規則可以傳送物理抗性。 API 不會從一種轉換為另一種，也不會計算傷害減免的百分比。 Armor 和實體別名讀取相同的欄位。
- 元素場有擴展 CharacterStatus (0x11)、type >= 4。該命令本身不檢查伺服器紀元。沒有這些欄位的 Compact/old 狀態會離開先前的快取；新玩家原本是0。抗毒不是Poisoned標誌；這也不是抵抗法術的技能。
- CharacterStatus在更改名字、健康狀況和自身特徵之前檢查所需的身體，然後將每個抵抗詞翻譯成帶符號的Int16。修剪後的強制主體不會改變先前的資料。可選尾部type6保留相同的規則；電阻指令不會從中讀取最大限制。
- 呼叫遊戲流上的讀取，並能夠透過腳本取消等待。不查詢狀態、不開啟目標、不發送資料包、不改變特性、不新增延遲。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。按不同大小寫的名稱選擇 - 直接腳本

**參數與執行流程：**

- sistance=" FiRe " 刪除尾隨空格後選擇火，且不區分大小寫。值還是有符號數；景象沒有出現。

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

### 2。比較數字和字串選擇器 - 腳本函數

**參數與執行流程：**

- 2選擇冷； 「毒」－毒藥。這些是選擇器，而不是serial。比較兩個快照回傳bool；中毒抗性並不能判斷角色是否中毒。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的最小電阻測試功能-腳本類

**參數與執行流程：**

- 最小值 =50 是要求的範例，而不是客戶端限制。 ResistanceAtLeast 拒絕遺失的玩家，讀取一個值並回傳 bool: true 或 false 如果值 >= 最小值。电阻本身不是bool。該函數的完整聲明如下。
- 選擇器從函數傳遞到GetResist，沒有任何改變；此範例使用「火」。此函數檢查 Player 是否存在，但不驗證任意選擇器，也不確認狀態的新鮮度。使用上面列表中的選擇器。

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

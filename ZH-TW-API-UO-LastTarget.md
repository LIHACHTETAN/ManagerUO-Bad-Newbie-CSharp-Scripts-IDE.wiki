[Українська](API-UO-LastTarget) · [Русский](RU-API-UO-LastTarget) · [English](EN-API-UO-LastTarget) · [Deutsch](DE-API-UO-LastTarget) · [Français](FR-API-UO-LastTarget) · [Italiano](IT-API-UO-LastTarget) · [Español](ES-API-UO-LastTarget) · [繁體中文](ZH-TW-API-UO-LastTarget) · [日本語](JA-API-UO-LastTarget) · [한국어](KO-API-UO-LastTarget)

# UO.LastTarget

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.LastTarget();
```

讀取最後儲存的目標物件的serial。

## 參數

沒有參數。

## 傳回值

int - serial/ID，不是type，也不是bool。 0 表示不存在目標物件；地面和靜態也有 serial 0，儘管可以儲存座標。所有 32 位元均被保留。要檢查非零 ID，請使用 != 0，而不是 > 0，或 == true。

## 行為

- 無參數。不開啟瞄準器，不選擇新目標，不攻擊或發送資料包。 LastTarget與LastAttack和LastStatus不同。正常選擇self不會取代最後一個目標；顯式的ClientMarkChar可以改變它。
- 在SetEntity，已知實體被保留。 X/Y；對於容器中的項目，這可能是內容的座標。 SetLand/SetStatic拯救所選點的世界X/Y。物件的後續移動/移除不會更改已儲存的座標。對於目前位置，請使用GetX/GetY(serial)。
- Clear 和 World.Clear 清晰錄製，包括儲存腳本時。顯式設定中的未知serial不會繼承之前的X/Y：它們會變成0。這不能保證目標存在於伺服器上。
- 透過單獨的指令讀取serial和X/Y不是原子的。對於目標物件LastTile儲存網路X/Y=65535；這不是已儲存的物件位置。對於地面/靜態LastTile(1)/(2)，讀取所選的X/Y。不帶括號的lasttarget是內建即時值，除非被變數覆蓋。
- World.Clear 调用ClearWorldState：重置活动回调、保存的目标和重播数据包。正常重置會保存歷史記錄。內部TargetLast僅將儲存的資料包傳送到活動伺服器目標；如果沒有歷史記錄或本地回調，它不會發送任何內容並保存目標。活动的客户端回调接收 null 一次作为取消：当响应为空时，ClientTargetResponsePresent 变为 1。完成選擇後不會再通知。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取儲存值 - 直接腳本

**參數與執行流程：**

- value 是指令的唯一結果；HEX 顯示ID，轉換。 ToString 為座標。該呼叫不會選擇任何內容。

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2。比較已儲存位置和目前位置 - 腳本功能

**參數與執行流程：**

- id — 已儲存serial。 Exists 檢查GetX/GetY 之前是否存在物件。保存的座標和當前座標可能有所不同。使用serial=0，範例會列印所選點，但0本身並不證明該點已被選擇。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整助手ReadTargetValue - 腳本類

**參數與執行流程：**

- 最小值/最大值指定助手結果的可接受範圍，而不是API參數。助手已完全定義； -1是它自己超出範圍的標誌。對於 ID，檢查儲存任何非零 serial，包括最高有效位，而不是範圍。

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

[Українська](API-UO-Attack) · [Русский](RU-API-UO-Attack) · [English](EN-API-UO-Attack) · [Deutsch](DE-API-UO-Attack) · [Français](FR-API-UO-Attack) · [Italiano](IT-API-UO-Attack) · [Español](ES-API-UO-Attack) · [繁體中文](ZH-TW-API-UO-Attack) · [日本語](JA-API-UO-Attack) · [한국어](KO-API-UO-Attack)

# UO.Attack

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Attack(object? arg0);
```

將攻擊請求定向到特定的serial。適合當目標已被使用者選擇或被其他團隊找到時；這裡沒有按服裝/距離進行獨立搜尋。

## 參數

- `id` — 序號 mobile：int、十進位/十六進位字串或可解析的物件名稱（例如 lasttarget 或名稱 AddObject）。不是 graphic/type 或类名。必需的参数； 0不是停止战斗的命令。若要選擇沒有 ID 的目標，請使用搜尋或遊戲目標。
- `ObjID` — 序號 mobile：int、十進位/十六進位字串或可解析的物件名稱（例如 lasttarget 或名稱 AddObject）。不是 graphic/type 或类名。必需的参数； 0不是停止战斗的命令。若要選擇沒有 ID 的目標，請使用搜尋或遊戲目標。

## 傳回值

void - 沒有值。將 UO.Attack(enemy) 寫在單獨的行上，而不是 var result=UO.Attack(...)。結束通話並不確認命中、損壞或伺服器接受。

## 行為

- 挑戰本身不會擊退死亡、遙遠、self、盟友、空serial或物品。檢查選定的目標；優選地從GetMobiles/FindMan過濾mobile。
- 使用标准GameActions.Attack：使用EnabledCriminalActionQuery进行犯罪攻击的问题是可能的。正常情況下，會更新LastAttack/NewTargetSystemSerial，並發送攻擊請求包。
- 此命令不會啟用 WarMode、不會雙擊滑鼠、不會規劃路線，也不會啟動重複攻擊循環。戰鬥模式和後續戰鬥的處理取決於伺服器。
- 對於具有未知物件名稱的字串，可能會發生解析錯誤。測試Exists證明了某個物體的存在，但並不能證明它是mobile；GetMobiles由手機給出。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查後攻擊最後選擇的即時目標 - 直接腳本

**參數與執行流程：**

- lasttarget可以是一個物品或一個友方角色。允許清單不包括這些情況； Attack 最多被呼叫一次。

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。首先找到敵人，然後在高度可用時攻擊 - 腳本功能

**參數與執行流程：**

- FindMan返回serial並且不攻擊。單獨加入IsDead檢查是因為FindMan沒有aliveOnly。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。具有單獨幾何檢查的最近目標 - 場景類

**參數與執行流程：**

- GetMobiles 已依最接近的=true 排序。如果第一個目標前面有一道牆，則檢查下一個目標；visibleOnly的存在本身並不能取代CheckLOS。伺服器驗證可能會有所不同。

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

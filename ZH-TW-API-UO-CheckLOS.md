[Українська](API-UO-CheckLOS) · [Русский](RU-API-UO-CheckLOS) · [English](EN-API-UO-CheckLOS) · [Deutsch](DE-API-UO-CheckLOS) · [Français](FR-API-UO-CheckLOS) · [Italiano](IT-API-UO-CheckLOS) · [Español](ES-API-UO-CheckLOS) · [繁體中文](ZH-TW-API-UO-CheckLOS) · [日本語](JA-API-UO-CheckLOS) · [한국어](KO-API-UO-CheckLOS)

# UO.CheckLOS

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.CheckLOS(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

透過 CheckPortableLineOfSight 檢查兩個地圖點之間的線路的局部通過性。

## 參數

- `Xfrom` — 來源 X：0..65535。
- `Yfrom` — 來源 Y：0..65535。
- `Zfrom` — 初始Z、int。
- `Xto` - 結束 X：0..65535。
- `Yto` - 結束 Y：0..65535。
- `Zto` — 最終Z、int。
- `WorldNum` — 0..255。非零長度的光束僅讀取目前載入的_world.Map/World.Map：via CheckWorldStep 需要的 WorldNum == _world.MapIndex 和即時 Player.Pathfinder。未載入或請求另一個方面；沒有地圖/角色/探路者或步驟不可用 - 0。排除相同的 X/Y 會跳過整個細胞週期：X/Y 位於 0..65535, WorldNum V 0..255 和abs(Zfrom-Zto)<=20 回報 1 即使沒有加載卡或卡號不同。這不是幾何或可達性的證明。結果是局部的，不是解決方案 LOS 伺服器.

## 傳回值

int 1 — 局部光線已到達 X/Y，最終高度與 Zto 的差異不超過 20； 0—無效座標、障礙物或檢查限制。

## 行為

- 光束使用 Bresenham 演算法傳播，最大步長為 4096。在每個單元格上，都會考慮BadLocations、CheckWorldStep 和返回的高度。
- 當LosOptions != 0 另外使用CheckLosCell時；位 0x100 檢查對角線兩側的正方形。本機幾何檢查不會驗證特定於伺服器的LOS規則，並且不會移動任何內容。
- 次要byte（值＆0xFF）選擇演算法1..4；CheckLosCell中次byte的其他值使用3演算法。演算法1/2阻擋牆壁和不可通行，3另外NoShoot，4僅使用0x200啟用NoShoot，僅使用0x400P18⟧。位元0x100也檢查每個對角波束步長的兩側單元是否有任何選定的演算法。 value=0 禁用額外的 CheckLosCell/對角線檢查，但 BadLocations 和 CheckWorldStep 保留。例如4+0x100+0x200+0x400選擇具有三個標誌的自訂； setter 保留原始的int，而不是標準化演算法。
- 非零長度的光束僅讀取目前載入的_world.Map/World.Map：via CheckWorldStep 需要的 WorldNum == _world.MapIndex 和即時 Player.Pathfinder。未載入或請求另一個方面；沒有地圖/角色/探路者或步驟不可用 - 0。排除相同的 X/Y 會跳過整個細胞週期：X/Y 位於 0..65535, WorldNum V 0..255 和abs(Zfrom-Zto)<=20 回報 1 即使沒有加載卡或卡號不同。這不是幾何或可達性的證明。結果是局部的，不是解決方案 LOS 伺服器.
- CheckLosCell 繞過一個單元格的載入陸地/靜態/多/項目。具有ABS的不可逾越的土地塊(rayZ-land.Z)<=20。靜態/多/項目標誌僅適用於圖塊範圍。Z-2 .. tile.Z+max(1,Height)+2;在檢查 Wall/Impassable/ 之前跳過允許的自訂窗口NoShoot。光束 X/Y 使用 Bresenham，最大 4096 步驟； Z 從表面獲取 CheckWorldStep，不插值到Zto，最終的高度公差為 20.

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。目前儲存格上的行 - 直接腳本

**參數與執行流程：**

- 相同的點在可接受的 X/Y/地圖範圍內通過。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

### 2。檢查相鄰單元格 - 腳本函數

**參數與執行流程：**

- 從本地地圖讀取相鄰單元格的高度和滲透率。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

### 3。座標無效－腳本類

**參數與執行流程：**

- 負 X 被拒絕，結果為 0，而不透過映射。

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```

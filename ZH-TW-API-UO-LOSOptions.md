[Українська](API-UO-LOSOptions) · [Русский](RU-API-UO-LOSOptions) · [English](EN-API-UO-LOSOptions) · [Deutsch](DE-API-UO-LOSOptions) · [Français](FR-API-UO-LOSOptions) · [Italiano](IT-API-UO-LOSOptions) · [Español](ES-API-UO-LOSOptions) · [繁體中文](ZH-TW-API-UO-LOSOptions) · [日本語](JA-API-UO-LOSOptions) · [한국어](KO-API-UO-LOSOptions)

# UO.LOSOptions

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? arg0);
```

讀取或保存本機選項掩碼 LOS runtime.

## 參數

- `value` - 選修的 int;無參數唯讀。在此線程中，不檢查範圍和各個位元。雅戈爾 byte (value & 0xFF) 選擇演算法 1..4;次要的其他意義 byte V CheckLosCell 使用演算法 3。演算法 1/2 堵牆且無法通行， 3 另外 NoShoot, 一個 4 包括 NoShoot 僅與 0x200 並僅跳過窗口障礙物 0x400。頁 0x100 另外檢查任何選定演算法的每個對角射線步驟的兩側單元。值=0 禁用額外的 CheckLosCell/對角線檢查，但是 BadLocations 和 CheckWorldStep 保持。例如 4+0x100+0x200+0x400 選擇具有三個標誌的自訂；設定器保存原始的 int，不是標準化演算法。

## 傳回值

int - 可能錄製後的狀態。 LosOptions。這是參數代碼/掩碼，不是bool，也不是可見性檢查的結果。

## 行為

- ExecuteClientApiCompatibility 分配狀態。 LosOptions 給定一個參數並傳回相同的欄位。此呼叫不執行CheckLOS，也不檢查牆壁。
- 該設定屬於運行時。它不能保證伺服器可見性，也不是穿越障礙的方法。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。
- 次要byte（值＆0xFF）選擇演算法1..4；CheckLosCell中次byte的其他值使用3演算法。演算法1/2阻擋牆壁和不可通行，3另外NoShoot，4僅使用0x200啟用NoShoot，僅使用0x400P18⟧。位元0x100也檢查每個對角波束步長的兩側單元是否有任何選定的演算法。 value=0 禁用額外的 CheckLosCell/對角線檢查，但 BadLocations 和 CheckWorldStep 保留。例如4+0x100+0x200+0x400選擇具有三個標誌的自訂； setter 保留原始的int，而不是標準化演算法。
- 非零長度的光束僅讀取目前載入的_world.Map/World.Map：via CheckWorldStep 需要的 WorldNum == _world.MapIndex 和即時 Player.Pathfinder。未載入或請求另一個方面；沒有地圖/角色/探路者或步驟不可用 - 0。排除相同的 X/Y 會跳過整個細胞週期：X/Y 位於 0..65535, WorldNum V 0..255 和abs(Zfrom-Zto)<=20 回報 1 即使沒有加載卡或卡號不同。這不是幾何或可達性的證明。結果是局部的，不是解決方案 LOS 伺服器.
- CheckLosCell 繞過一個單元格的載入陸地/靜態/多/項目。具有ABS的不可逾越的土地塊(rayZ-land.Z)<=20。靜態/多/項目標誌僅適用於圖塊範圍。Z-2 .. tile.Z+max(1,Height)+2;在檢查 Wall/Impassable/ 之前跳過允許的自訂窗口NoShoot。光束 X/Y 使用 Bresenham，最大 4096 步驟； Z 從表面獲取 CheckWorldStep，不插值到Zto，最終的高度公差為 20.

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取或保存本機選項掩碼 LOS runtime.

```csharp
UO.Print(UO.LOSOptions());
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 分配狀態。 LosOptions 給定一個參數並傳回相同的欄位。此呼叫不執行CheckLOS，也不檢查牆壁。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 該設定屬於運行時。它不能保證伺服器可見性，也不是穿越障礙的方法。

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
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

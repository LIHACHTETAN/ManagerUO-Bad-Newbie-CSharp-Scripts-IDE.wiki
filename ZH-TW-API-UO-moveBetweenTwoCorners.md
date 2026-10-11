[Українська](API-UO-moveBetweenTwoCorners) · [Русский](RU-API-UO-moveBetweenTwoCorners) · [English](EN-API-UO-moveBetweenTwoCorners) · [Deutsch](DE-API-UO-moveBetweenTwoCorners) · [Français](FR-API-UO-moveBetweenTwoCorners) · [Italiano](IT-API-UO-moveBetweenTwoCorners) · [Español](ES-API-UO-moveBetweenTwoCorners) · [繁體中文](ZH-TW-API-UO-moveBetweenTwoCorners) · [日本語](JA-API-UO-moveBetweenTwoCorners) · [한국어](KO-API-UO-moveBetweenTwoCorners)

# UO.moveBetweenTwoCorners

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? arg0);
```

兩側方塊被遮蔽的對角線解析度。

## 參數

- `value` — 可選的新值。 0 禁止，非零變為1。無論客戶端的配置如何，伺服器都可能拒絕此類傳遞。

## 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

## 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=0。 0 禁止，非零變為1。無論客戶端的配置如何，伺服器都可能拒絕此類傳遞。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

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
        var previous = UO.moveBetweenTwoCorners();
        UO.moveBetweenTwoCorners(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveBetweenTwoCorners(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

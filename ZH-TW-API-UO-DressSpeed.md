[Українська](API-UO-DressSpeed) · [Русский](RU-API-UO-DressSpeed) · [English](EN-API-UO-DressSpeed) · [Deutsch](DE-API-UO-DressSpeed) · [Français](FR-API-UO-DressSpeed) · [Italiano](IT-API-UO-DressSpeed) · [Español](ES-API-UO-DressSpeed) · [繁體中文](ZH-TW-API-UO-DressSpeed) · [日本語](JA-API-UO-DressSpeed) · [한국어](KO-API-UO-DressSpeed)

# UO.DressSpeed

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

讀取或設定目前運轉時間中穿衣/脫衣操作之間的暫停。有助于避免针对服务器规则过快地发送一系列操作。

## 參數

- `value` - 可選毫秒。不帶爭論－閱讀；帶參數的值限制為10..10000。如果沒有設定延遲時，runtime的初始值可以是0；您不能使用此指令寫入0。

## 傳回值

不含參數：int，目前毫秒。帶參數：null，無回傳值；然後單獨讀取UO.DressSpeed()。這不是bool。

## 行為

- EquipItems/UnequipItems 在接受操作之後、下一個元素之前應用DressSpeed； Disarm/Undress - 在每個佔用層之後。當提款被接受時，提款仍遵守DropDelay。其他運行時的相同設定不變；加速不會超越伺服器限制。
- [UO.EquipItems](ZH-TW-API-UO-EquipItems) · [UO.UnequipItems](ZH-TW-API-UO-UnequipItems) · [UO.DressSpeed](ZH-TW-API-UO-DressSpeed) · [UO.DropDelay](ZH-TW-API-UO-DropDelay) · [UO.ObjAtLayerEx](ZH-TW-API-UO-ObjAtLayerEx)

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 DressSpeed - 1 - 直接脚本

**參數與執行流程：**

- 讀取目前暫停並選擇下一組的最小值； 0表示尚未設定的延遲。

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 DressSpeed — 2 — 腳本函數

**參數與執行流程：**

- 設定350 ms並單獨檢查儲存值。您不能將 setter 的結果指派給變數：setter 傳回 Unit。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

### 3。 DressSpeed - 3 - 場景類

**參數與執行流程：**

- ConfigureDressDelay 接受腳本設定。 15000僅限於10000毫秒；助手傳回實際保存的毫秒數。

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```

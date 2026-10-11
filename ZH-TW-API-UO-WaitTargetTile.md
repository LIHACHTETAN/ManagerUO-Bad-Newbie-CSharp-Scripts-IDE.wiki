[Українська](API-UO-WaitTargetTile) · [Русский](RU-API-UO-WaitTargetTile) · [English](EN-API-UO-WaitTargetTile) · [Deutsch](DE-API-UO-WaitTargetTile) · [Français](FR-API-UO-WaitTargetTile) · [Italiano](IT-API-UO-WaitTargetTile) · [Español](ES-API-UO-WaitTargetTile) · [繁體中文](ZH-TW-API-UO-WaitTargetTile) · [日本語](JA-API-UO-WaitTargetTile) · [한국어](KO-API-UO-WaitTargetTile)

# UO.WaitTargetTile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.WaitTargetTile(object? arg0);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

準備帶有可選圖塊圖形的座標目標。

## 參數

- `selector` - 僅以單一參數形式：字串「lasttile」重複儲存的點。
- `type` - 圖形/type 平鋪，0..65535，而非 serial。零表示沒有指定圖形的座標目標。以四個參數的形式出現； x/y/z 形式等於 0。
- `X` — 目前地圖上的世界 X 座標，0..65535。這不是螢幕像素或阿甘座標。
- `x` — 目前地圖上的世界 X 座標，0..65535。這不是螢幕像素或阿甘座標。
- `Y` — 目前地圖上的世界 Y 座標，0..65535。
- `y` — 目前地圖上的世界 Y 座標，0..65535。
- `Z` - 遊戲點的高度，用於網路目標使用 -128..127。這不是地板或設備層。
- `z` - 遊戲點的高度，用於網路目標使用 -128..127。這不是地板或設備層。

## 傳回值

void - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。元資料object？對於相容的形式不會改變實際結果void。

## 行為

- 團隊只準備回應：它本身不使用物品、技能或咒語。下一個伺服器目標在處理客戶端訊框時接收準備好的目標。
- 連續的呼叫形成一個公共的客戶端隊列。物件和座標目標一次處理一個；本地選擇視窗ClientRequest*/Info/container不消耗它。
- CancelWaitTarget 清除佇列。 TerminateAll 徹底清潔；停止仍在運作的過程也會使其自身的待處理回應無效。完成一個簡短的程序通常不會取消準備好的目標。
- 發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。沒有 graphic 的座標 - 直接腳本

**參數與執行流程：**

- x=1445, y=1690, z=0;缺失的type等於0。
- 这就是世界的重点。此指令不會移動角色或將物品放入口中。

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

### 2。明確指定 graphictile - 腳本函數

**參數與執行流程：**

- type=0x0CCA — 圖形範例；使用所選圖塊的真實type。 x/y/z 是它的世界位置。
- 圖形和座標必須描述所需的地圖物件；伺服器檢查目標的有效性。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

### 3。重複最後一個目標的保存點 - 腳本類

**參數與執行流程：**

- 選擇器只允許最後一個字串，不區分大小寫。單參數形式的另一個字串或數字會導致錯誤。
- 使用 TargetManager 中圖塊的最後欄位。在第一次選擇之前，它們可以為零：首先在遊戲中選擇所需的點。三個或四個參數允許您明確設定它。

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```

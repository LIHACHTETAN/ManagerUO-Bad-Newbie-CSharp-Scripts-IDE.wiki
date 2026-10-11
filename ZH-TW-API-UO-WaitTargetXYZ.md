[Українська](API-UO-WaitTargetXYZ) · [Русский](RU-API-UO-WaitTargetXYZ) · [English](EN-API-UO-WaitTargetXYZ) · [Deutsch](DE-API-UO-WaitTargetXYZ) · [Français](FR-API-UO-WaitTargetXYZ) · [Italiano](IT-API-UO-WaitTargetXYZ) · [Español](ES-API-UO-WaitTargetXYZ) · [繁體中文](ZH-TW-API-UO-WaitTargetXYZ) · [日本語](JA-API-UO-WaitTargetXYZ) · [한국어](KO-API-UO-WaitTargetXYZ)

# UO.WaitTargetXYZ

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.WaitTargetXYZ(object? arg0, object? arg1, object? arg2);
```

為下一個伺服器視線準備一個座標目標graphic=0。

## 參數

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

### 1。指定世界上的一個點 - 直接腳本

**參數與執行流程：**

- X=1445，Y=1690，Z=0。圖形等於0。
- 當伺服器座標視線出現時，將發送回應。

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

### 2。在字元下使用點 - 腳本函數

**參數與執行流程：**

- X/Y/Z 是從您自己的角色中讀取的。
- 這是一個座標目標，而不是角色的 serial 上的 object 目標。對於後者你需要WaitTargetSelf。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

### 3。準備工具點 - 腳本類

**參數與執行流程：**

- 將座標替換為提取點。 UseType正在背包裡尋找任意顏色的鏟子type=0x0F39。
- 如果沒有合適的工具，請透過 CancelWaitTarget 移除準備工作，然後再進行另一個操作。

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
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```

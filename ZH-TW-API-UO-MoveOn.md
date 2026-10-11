[Українська](API-UO-MoveOn) · [Русский](RU-API-UO-MoveOn) · [English](EN-API-UO-MoveOn) · [Deutsch](DE-API-UO-MoveOn) · [Français](FR-API-UO-MoveOn) · [Italiano](IT-API-UO-MoveOn) · [Español](ES-API-UO-MoveOn) · [繁體中文](ZH-TW-API-UO-MoveOn) · [日本語](JA-API-UO-MoveOn) · [한국어](KO-API-UO-MoveOn)

# UO.MoveOn

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.MoveOn();
```

啟用相容的 PMove 關鍵步驟。

## 參數

沒有參數。

## 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

## 行為

- 更改運行時狀態中的MoveEnabled標誌。這不是通用字元鎖定：NewMoveXY、MoveXYZ、Step 和滑鼠不受此標誌控制。
- MoveOff 不會停止已經運作的探路者；它需要MoverStop。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。更改關鍵步驟解決方案 - 直接腳本

**參數與執行流程：**

- 沒有爭論。
- PMove 標誌已更改，沒有傳回值。

```csharp
UO.MoveOn();
```

### 2。明確允許下一個 PMove - 腳本函數

**參數與執行流程：**

- MoveOn包含PMove之前的關鍵步驟； MoveOff正常完成後關閉。
- 這些是順序命令；禁用標誌並不意味著所有程式都緊急停止。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

### 3。恢復 PMove 之前的關鍵移動 - 腳本類

**參數與執行流程：**

- MoveOn 啟用相容的 PMove 關鍵步驟，且不傳回值。透過座標檢查運動結果； MoveOn 不控制所有運動模式。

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
        UO.MoveOn();
        int destinationX = UO.GetX() + 1;
        int destinationY = UO.GetY();
        UO.PMove(destinationX, destinationY);
        UO.Print($"Reached requested tile: {UO.GetX() == destinationX && UO.GetY() == destinationY}");
        return null;
    }
}
```

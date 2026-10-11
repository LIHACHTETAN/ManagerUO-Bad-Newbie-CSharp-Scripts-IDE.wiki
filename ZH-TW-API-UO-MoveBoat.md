[Українська](API-UO-MoveBoat) · [Русский](RU-API-UO-MoveBoat) · [English](EN-API-UO-MoveBoat) · [Deutsch](DE-API-UO-MoveBoat) · [Français](FR-API-UO-MoveBoat) · [Italiano](IT-API-UO-MoveBoat) · [Español](ES-API-UO-MoveBoat) · [繁體中文](ZH-TW-API-UO-MoveBoat) · [日本語](JA-API-UO-MoveBoat) · [한국어](KO-API-UO-MoveBoat)

# UO.MoveBoat

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

詢問船的方向和速度。

## 參數

- `Direction` —int，初級 3 位元設定方向 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` - int，僅限於0..255並減少為byte； 0——停止請求。協定代碼，而不是單元/秒的速度。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 橋接。 MoveBoat呼叫BoatMovingManager。 MoveRequest((Direction)(方向&7),钳位(速度,0,255))。目前的船隻和控制權由客戶端/伺服器決定。
- 不透過探路者移動角色，不等待步驟，也不回到船座標。伺服器可能會拒絕該請求。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 詢問船的方向和速度。

```csharp
UO.MoveBoat(0, 1);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 橋接。 MoveBoat呼叫BoatMovingManager。 MoveRequest((Direction)(方向&7),钳位(速度,0,255))。目前的船隻和控制權由客戶端/伺服器決定。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不透過探路者移動角色，不等待步驟，也不回到船座標。伺服器可能會拒絕該請求。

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

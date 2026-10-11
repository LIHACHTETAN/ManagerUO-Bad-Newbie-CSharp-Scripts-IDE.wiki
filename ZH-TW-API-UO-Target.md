[Українська](API-UO-Target) · [Русский](RU-API-UO-Target) · [English](EN-API-UO-Target) · [Deutsch](DE-API-UO-Target) · [Français](FR-API-UO-Target) · [Italiano](IT-API-UO-Target) · [Español](ES-API-UO-Target) · [繁體中文](ZH-TW-API-UO-Target) · [日本語](JA-API-UO-Target) · [한국어](KO-API-UO-Target)

# UO.Target

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Target();
void UO.Target(object? arg0);
void UO.Target(object? arg0, object? arg1);
void UO.Target(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

取消/設定預期目標或發送明確的目標資料包。

## 參數

- `object` — 一個參數：serial/別名透過 WaitTargetObject 放置。沒有參數 - CancelTarget。
- `targetKey` — ID 目標查詢的 int 參數的 2/7 形式，通常為 UO.TargetID()。它直接傳遞到包中，而不是按鍵。
- `target` — 表格2：serial/別名或「lasttile」。形狀7：serial物件；「ground」離開serial=0。
- 僅`targetType` - 7 形式：協議類型目標，通常為 0 物件、1 圖塊。可簡化為 byte。
- `type` - 僅形式 7: graphic 以及圖塊/未知物體的世界座標； graphic/X/Y 減少到 ushort, Z 到 sbyte。對於已知的實體橋，將它們替換為實際的實體欄位。
- `x` - 僅形式 7: graphic 以及圖塊/未知物體的世界座標； graphic/X/Y 減少到 ushort, Z 到 sbyte。對於已知的實體橋，將它們替換為實際的實體欄位。
- `y` - 僅形式 7: graphic 以及圖塊/未知物體的世界座標； graphic/X/Y 減少到 ushort, Z 到 sbyte。對於已知的實體橋，將它們替換為實際的實體欄位。
- `z` - 僅形式 7: graphic 以及圖塊/未知物體的世界座標； graphic/X/Y 減少到 ushort, Z 到 sbyte。對於已知的實體橋，將它們替換為實際的實體欄位。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 沒有/只有一個參數的表單沿著 ExecuteLegacyManualAlias 並控制佇列。 2/7 形式直接呼叫Target 並發送一個Send_TargetObject，而不是下一個目標的佇列。
- 在2形式中，「lasttile」取儲存的目標圖塊的graphic/X/Y/Z；它的缺席會顯示一則訊息。未知的物件別名也會顯示一則訊息。 7 與 targetType=0 試解析 serial；其他型態剩下serial=0。
- Bridge.Target 不檢查活動遊標/匹配targetKey；透過當前ID。不要使用先前請求中的舊密鑰。該調用不會等待伺服器接受。
- 2/7參數的明確形式直接傳送封包：負數serial變為0，targetKey減少為uint；此分支不會清除本地遊標/佇列或更新TicksTarget。 TargetToObject/TargetToTile 使用不同的路徑來實現客戶的主動目標。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 取消/設定預期目標或發送明確的目標資料包。

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 沒有/只有一個參數的表單沿著 ExecuteLegacyManualAlias 並控制佇列。 2/7 形式直接呼叫Target 並發送一個Send_TargetObject，而不是下一個目標的佇列。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Bridge.Target 不檢查活動遊標/匹配targetKey；透過當前ID。不要使用先前請求中的舊密鑰。該調用不會等待伺服器接受。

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

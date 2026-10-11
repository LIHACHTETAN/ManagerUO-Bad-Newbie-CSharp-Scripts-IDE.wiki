[Українська](API-UO-PartyPrivateMessageTo) · [Русский](RU-API-UO-PartyPrivateMessageTo) · [English](EN-API-UO-PartyPrivateMessageTo) · [Deutsch](DE-API-UO-PartyPrivateMessageTo) · [Français](FR-API-UO-PartyPrivateMessageTo) · [Italiano](IT-API-UO-PartyPrivateMessageTo) · [Español](ES-API-UO-PartyPrivateMessageTo) · [繁體中文](ZH-TW-API-UO-PartyPrivateMessageTo) · [日本語](JA-API-UO-PartyPrivateMessageTo) · [한국어](KO-API-UO-PartyPrivateMessageTo)

# UO.PartyPrivateMessageTo

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.PartyPrivateMessageTo(object? arg0, object? arg1);
```

向群組成員發送私人訊息。

## 參數

- `ObjID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `Msg` — 透過 ToString 發送文字；儲存為已傳送。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- PartySay 取得 Text(1) 與 Arg(0); GameActions.SayParty(text, serial) 將訊息定址到傳輸的serial。順序是先ObjID，然後Msg。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 向群組成員發送私人訊息。

```csharp
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- PartySay 取得 Text(1) 與 Arg(0); GameActions.SayParty(text, serial) 將訊息定址到傳輸的serial。順序是先ObjID，然後Msg。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        UO.PartyPrivateMessageTo(id, "Ready");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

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
        SendPartyMessage(UO.GetSerial("lasttarget"), "Ready");
        return null;
    }

    void SendPartyMessage(dynamic id, dynamic message)
    {
        if (Truth(id != "0x00000000") && Truth(Len(message) > 0))
        {
            UO.PartyPrivateMessageTo(id, message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

[Українська](API-UO-ConColor) · [Русский](RU-API-UO-ConColor) · [English](EN-API-UO-ConColor) · [Deutsch](DE-API-UO-ConColor) · [Français](FR-API-UO-ConColor) · [Italiano](IT-API-UO-ConColor) · [Español](ES-API-UO-ConColor) · [繁體中文](ZH-TW-API-UO-ConColor) · [日本語](JA-API-UO-ConColor) · [한국어](KO-API-UO-ConColor)

# UO.ConColor

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ConColor(object? arg0);
```

為該腳本運行時的後續系統訊息設定 UO hue。

## 參數

- `color` - UO hue，而非 RGB。數字或十六進位字串；橋接器使用低16位。不要與graphic/type混淆。範例中的0x0044 就是所選的hue。

## 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

## 行為

- 影響後續的UO.ClientPrint、UO.AddToJournal和UO.AddToSystemJournal。不重新著色先前的行，不更改 SpeechHue 配置文件，並且在沒有顏色參數的情況下不更改 UO.Print 的顏色。舊的顏色獲取器不在這裡：將選定的常規hue儲存在其變數中。
- [UO.Print](ZH-TW-API-UO-Print) · [UO.CharPrint](ZH-TW-API-UO-CharPrint) · [UO.Say](ZH-TW-API-UO-Say) · [UO.ConColor](ZH-TW-API-UO-ConColor)

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 UO.ConColor - 1 - 直接脚本

**參數與執行流程：**

- 0x0044 成為下一條系統線的顏色。 ConColor本身不印任何東西。

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

### 2。 UO.ConColor — 2 — 腳本函數

**參數與執行流程：**

- 正常的Print保留其0x03B2顏色，AddToJournal使用指定的0x0044。兩個訊息都是本地訊息。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

### 3。 UO.ConColor - 3 - 場景類

**參數與執行流程：**

- usualHue=0x0440顯然是選擇的正常顏色，而不是讀取的舊值。 try使用暫時的0x0035；`finally` 返回usualHue，然後下一行再次以正常顏色列印。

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

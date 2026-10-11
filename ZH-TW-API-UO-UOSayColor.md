[Українська](API-UO-UOSayColor) · [Русский](RU-API-UO-UOSayColor) · [English](EN-API-UO-UOSayColor) · [Deutsch](DE-API-UO-UOSayColor) · [Français](FR-API-UO-UOSayColor) · [Italiano](IT-API-UO-UOSayColor) · [Español](ES-API-UO-UOSayColor) · [繁體中文](ZH-TW-API-UO-UOSayColor) · [日本語](JA-API-UO-UOSayColor) · [한국어](KO-API-UO-UOSayColor)

# UO.UOSayColor

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.UOSayColor(object? arg0, object? arg1);
```

將角色的正常語音傳送到伺服器：例如，向銀行家發送地址或向寵物發送命令。

## 參數

- `Color` - UO hue，而非 RGB。數字或十六進位字串；橋接器使用低 16 位元。不要與graphic/type混淆。範例中的0x0044 就是所選的hue。對於協議版本2.0.0及更高版本，客戶端發送Unicode語音；對於較年長的人 - ASCII 演講。名稱 SayU 不會強制舊協定採用 Unicode。無明顯顏色時，取輪廓的SpeechHue；UO.UOSayColor中的0xFFFF也選這個顏色。文字被傳送到伺服器，但腳本不會將其作為程式碼執行。

## 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

## 行為

- 對於協議版本2.0.0及更高版本，客戶端發送Unicode語音；對於較老的 - ASCII 演講。 SayU 這個名字並沒有強制舊協定採用 Unicode。如果沒有明確的顏色，則採用輪廓的SpeechHue； UO.UOSayColor中的0xFFFF也選擇此顏色。文字被傳送到伺服器，但腳本不會將其作為程式碼執行。
- [UO.Print](ZH-TW-API-UO-Print) · [UO.CharPrint](ZH-TW-API-UO-CharPrint) · [UO.Say](ZH-TW-API-UO-Say) · [UO.ConColor](ZH-TW-API-UO-ConColor)

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。聯絡銀行家 - 直接腳本

**參數與執行流程：**

- 發貨前檢查Connected。 Bank 是一行語音，不是名稱API。要開設銀行，您通常需要附近有合適的NPC；如果伺服器使用不同的短語，請替換它。

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。對按名稱選擇的寵物發出命令 - 腳本功能

**參數與執行流程：**

- petName是你的寵物的名字，這裡是Shadow。它組成了一行《Shadow follow me》。這是讓你的寵物跟隨你的命令，而不是讓你的角色移動的UO.Follow。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。僅在超載時詢問銀行 - 腳本類

**參數與執行流程：**

- RequestBankIfHeavy 檢查連接和可靠的正最大重量。只有當過載時，它才會發送bank並返回1作為已發送請求的標誌。 0—請求未發送。這個結果屬於助手，而不是語音命令。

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

[Українська](API-UO-Inj2EUO) · [Русский](RU-API-UO-Inj2EUO) · [English](EN-API-UO-Inj2EUO) · [Deutsch](DE-API-UO-Inj2EUO) · [Français](FR-API-UO-Inj2EUO) · [Italiano](IT-API-UO-Inj2EUO) · [Español](ES-API-UO-Inj2EUO) · [繁體中文](ZH-TW-API-UO-Inj2EUO) · [日本語](JA-API-UO-Inj2EUO) · [한국어](KO-API-UO-Inj2EUO)

# UO.Inj2EUO

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.Inj2EUO(object? arg0);
```

對於 EasyUO，使用字母 A..Z 編碼32位數serial。

## 參數

- `serialValue` — 到NumberConversions.ToInt 的數字，然後是保留位的無符號 uint。對於別名，首先取得GetSerial/Hex2Int。

## 傳回值

string 是常用的基數26，其中 A=0..Z=25。零給出“A”。這不是十六進位或物件名稱。

## 行為

- 演算法在左側插入字母 A + 值 % 26 並將 uint 除以 26 為零。這是專案自己的轉換，不是Excel A1列號。
- EUO2Inj 執行反向轉換為十六進位字串。編碼不會建立對象，也不會向客戶端請求對象。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 對於 EasyUO，使用字母 A..Z 編碼32位數serial。

```csharp
UO.Print(UO.Inj2EUO(0));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 演算法在左側插入字母 A + 值 % 26 並將 uint 除以 26 為零。這是專案自己的轉換，不是Excel A1列號。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- EUO2Inj 執行反向轉換為十六進位字串。編碼不會建立對象，也不會向客戶端請求對象。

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```

[Українська](API-UO-PlayWav) · [Русский](RU-API-UO-PlayWav) · [English](EN-API-UO-PlayWav) · [Deutsch](DE-API-UO-PlayWav) · [Français](FR-API-UO-PlayWav) · [Italiano](IT-API-UO-PlayWav) · [Español](ES-API-UO-PlayWav) · [繁體中文](ZH-TW-API-UO-PlayWav) · [日本語](JA-API-UO-PlayWav) · [한국어](KO-API-UO-PlayWav)

# UO.PlayWav

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.PlayWav(object? arg0);
```

播放本地音訊檔案。

## 參數

- `file` — 音訊檔案的路徑。絕對路徑被保留，相對路徑從CUOEnviroment.ExecutablePath解析。副檔名本身不被檢查：檔案讀取SoundEffect.FromStream。
- `FileName` — 音訊檔案的路徑。絕對路徑被保留，相對路徑從CUOEnviroment.ExecutablePath解析。副檔名本身不被檢查：檔案讀取SoundEffect.FromStream。

## 傳回值

數位標誌 int：1 - sound.Play() 已接受，0 - 無檔案、播放失敗或捕獲錯誤。這不是播放結束。

## 行為

- Bridge 開啟檔案進行讀取，解碼SoundEffect.FromStream，將接收到的聲音儲存在有限的 _sounds 清單中，並在達到限制時刪除/處置舊的聲音。
- 如果檔案/錯誤不存在，則會顯示一則訊息，結果為0。該命令不會等待聲音結束，也不會將檔案傳輸到伺服器。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 播放本地音訊檔案。

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge 開啟檔案進行讀取，解碼SoundEffect.FromStream，將接收到的聲音儲存在有限的 _sounds 清單中，並在達到限制時刪除/處置舊的聲音。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 如果檔案/錯誤不存在，則會顯示一則訊息，結果為0。該命令不會等待聲音結束，也不會將檔案傳輸到伺服器。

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

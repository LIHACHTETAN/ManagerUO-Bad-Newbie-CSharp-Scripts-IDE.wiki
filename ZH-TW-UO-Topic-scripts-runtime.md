[Українська](UO-Topic-scripts-runtime) · [Русский](RU-UO-Topic-scripts-runtime) · [English](EN-UO-Topic-scripts-runtime) · [Deutsch](DE-UO-Topic-scripts-runtime) · [Français](FR-UO-Topic-scripts-runtime) · [Italiano](IT-UO-Topic-scripts-runtime) · [Español](ES-UO-Topic-scripts-runtime) · [繁體中文](ZH-TW-UO-Topic-scripts-runtime) · [日本語](JA-UO-Topic-scripts-runtime) · [한국어](KO-UO-Topic-scripts-runtime)

# 腳本和運行時

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

啟動、暫停、停止腳本和程序、實例資訊、事件和等待。 Terminate和StopScript在不同的執行等級上運行。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| StartScript | [UO.StartScript](ZH-TW-API-UO-StartScript) |
| StopScript | [UO.StopScript](ZH-TW-API-UO-StopScript) |
| StopAllScripts | [UO.StopAllScripts](ZH-TW-API-UO-StopAllScripts) |
| PauseResumeScript | [UO.PauseResumeScript](ZH-TW-API-UO-PauseResumeScript) |
| Script State | [UO.GetScriptState](ZH-TW-API-UO-GetScriptState) |
| Script List | [UO.GetScriptsList](ZH-TW-API-UO-GetScriptsList) · [UO.GetScriptsCount](ZH-TW-API-UO-GetScriptsCount) |
| Script Name | [UO.GetScriptName](ZH-TW-API-UO-GetScriptName) · [UO.SetScriptName](ZH-TW-API-UO-SetScriptName) |
| Script Path | [UO.GetScriptPath](ZH-TW-API-UO-GetScriptPath) |
| CallSub | [UO.CallSub](ZH-TW-API-UO-CallSub) |
| SubExists | [UO.SubExists](ZH-TW-API-UO-SubExists) |
| Events | [UO.SetEvent](ZH-TW-API-UO-SetEvent) · [UO.SetEventProc](ZH-TW-API-UO-SetEventProc) |
| Timers | [UO.Timer](ZH-TW-API-UO-Timer) · UO.Wait |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](ZH-TW-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](ZH-TW-API-UO-SetPauseScriptOnDisconnectStatus) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 腳本生命週期

[UO.StartScript](ZH-TW-API-UO-StartScript) · [UO.StopScript](ZH-TW-API-UO-StopScript) · [UO.StopAllScripts](ZH-TW-API-UO-StopAllScripts) · [UO.PauseResumeScript](ZH-TW-API-UO-PauseResumeScript) · [UO.GetScriptName](ZH-TW-API-UO-GetScriptName) · [UO.SetScriptName](ZH-TW-API-UO-SetScriptName) · [UO.GetScriptPath](ZH-TW-API-UO-GetScriptPath) · [UO.GetScriptsCount](ZH-TW-API-UO-GetScriptsCount) · [UO.GetScriptsList](ZH-TW-API-UO-GetScriptsList) · [UO.GetScriptState](ZH-TW-API-UO-GetScriptState) · [UO.Exec](ZH-TW-API-UO-Exec) · [UO.Launch](ZH-TW-API-UO-Launch)

### 程序/活動

[UO.CallSub](ZH-TW-API-UO-CallSub) · [UO.SubExists](ZH-TW-API-UO-SubExists) · [UO.FunRunning](ZH-TW-API-UO-FunRunning) · [UO.Terminate](ZH-TW-API-UO-Terminate) · [UO.TerminateAll](ZH-TW-API-UO-TerminateAll) · [UO.SetEvent](ZH-TW-API-UO-SetEvent) · [UO.SetEventProc](ZH-TW-API-UO-SetEventProc)

### 定時器 / Waiting

UO.Wait · [UO.Waiting](ZH-TW-API-UO-Waiting) · [UO.Timer](ZH-TW-API-UO-Timer) · [UO.Time](ZH-TW-API-UO-Time) · [UO.Date](ZH-TW-API-UO-Date)

### Disconnect 行為

[UO.GetPauseScriptOnDisconnectStatus](ZH-TW-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](ZH-TW-API-UO-SetPauseScriptOnDisconnectStatus)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetScriptsList

[參數、結果及所有場景](ZH-TW-API-UO-GetScriptsList)

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### UO.TerminateAll

[參數、結果及所有場景](ZH-TW-API-UO-TerminateAll)

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

[Українська](UO-Topic-scripts-runtime) · [Русский](RU-UO-Topic-scripts-runtime) · [English](EN-UO-Topic-scripts-runtime) · [Deutsch](DE-UO-Topic-scripts-runtime) · [Français](FR-UO-Topic-scripts-runtime) · [Italiano](IT-UO-Topic-scripts-runtime) · [Español](ES-UO-Topic-scripts-runtime) · [繁體中文](ZH-TW-UO-Topic-scripts-runtime) · [日本語](JA-UO-Topic-scripts-runtime) · [한국어](KO-UO-Topic-scripts-runtime)

# スクリプトとランタイム

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

スクリプトとプロシージャ、インスタンス情報、イベントを開始、一時停止、停止し、待機します。 Terminate と StopScript は異なる実行レベルで動作します。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| StartScript | [UO.StartScript](JA-API-UO-StartScript) |
| StopScript | [UO.StopScript](JA-API-UO-StopScript) |
| StopAllScripts | [UO.StopAllScripts](JA-API-UO-StopAllScripts) |
| PauseResumeScript | [UO.PauseResumeScript](JA-API-UO-PauseResumeScript) |
| Script State | [UO.GetScriptState](JA-API-UO-GetScriptState) |
| Script List | [UO.GetScriptsList](JA-API-UO-GetScriptsList) · [UO.GetScriptsCount](JA-API-UO-GetScriptsCount) |
| Script Name | [UO.GetScriptName](JA-API-UO-GetScriptName) · [UO.SetScriptName](JA-API-UO-SetScriptName) |
| Script Path | [UO.GetScriptPath](JA-API-UO-GetScriptPath) |
| CallSub | [UO.CallSub](JA-API-UO-CallSub) |
| SubExists | [UO.SubExists](JA-API-UO-SubExists) |
| Events | [UO.SetEvent](JA-API-UO-SetEvent) · [UO.SetEventProc](JA-API-UO-SetEventProc) |
| Timers | [UO.Timer](JA-API-UO-Timer) · UO.Wait |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](JA-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](JA-API-UO-SetPauseScriptOnDisconnectStatus) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### スクリプトのライフサイクル

[UO.StartScript](JA-API-UO-StartScript) · [UO.StopScript](JA-API-UO-StopScript) · [UO.StopAllScripts](JA-API-UO-StopAllScripts) · [UO.PauseResumeScript](JA-API-UO-PauseResumeScript) · [UO.GetScriptName](JA-API-UO-GetScriptName) · [UO.SetScriptName](JA-API-UO-SetScriptName) · [UO.GetScriptPath](JA-API-UO-GetScriptPath) · [UO.GetScriptsCount](JA-API-UO-GetScriptsCount) · [UO.GetScriptsList](JA-API-UO-GetScriptsList) · [UO.GetScriptState](JA-API-UO-GetScriptState) · [UO.Exec](JA-API-UO-Exec) · [UO.Launch](JA-API-UO-Launch)

### 手続き・イベント

[UO.CallSub](JA-API-UO-CallSub) · [UO.SubExists](JA-API-UO-SubExists) · [UO.FunRunning](JA-API-UO-FunRunning) · [UO.Terminate](JA-API-UO-Terminate) · [UO.TerminateAll](JA-API-UO-TerminateAll) · [UO.SetEvent](JA-API-UO-SetEvent) · [UO.SetEventProc](JA-API-UO-SetEventProc)

### タイマー / Waiting

UO.Wait · [UO.Waiting](JA-API-UO-Waiting) · [UO.Timer](JA-API-UO-Timer) · [UO.Time](JA-API-UO-Time) · [UO.Date](JA-API-UO-Date)

### Disconnect 動作

[UO.GetPauseScriptOnDisconnectStatus](JA-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](JA-API-UO-SetPauseScriptOnDisconnectStatus)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetScriptsList

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetScriptsList)

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### UO.TerminateAll

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-TerminateAll)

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

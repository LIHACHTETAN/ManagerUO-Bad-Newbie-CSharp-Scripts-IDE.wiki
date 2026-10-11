[Українська](UO-Topic-scripts-runtime) · [Русский](RU-UO-Topic-scripts-runtime) · [English](EN-UO-Topic-scripts-runtime) · [Deutsch](DE-UO-Topic-scripts-runtime) · [Français](FR-UO-Topic-scripts-runtime) · [Italiano](IT-UO-Topic-scripts-runtime) · [Español](ES-UO-Topic-scripts-runtime) · [繁體中文](ZH-TW-UO-Topic-scripts-runtime) · [日本語](JA-UO-Topic-scripts-runtime) · [한국어](KO-UO-Topic-scripts-runtime)

# 스크립트 및 런타임

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

시작, 일시 중지, 중지 스크립트 및 프로시저, 인스턴스 정보, 이벤트 및 대기. Terminate 및 StopScript는 서로 다른 실행 수준에서 작동합니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| StartScript | [UO.StartScript](KO-API-UO-StartScript) |
| StopScript | [UO.StopScript](KO-API-UO-StopScript) |
| StopAllScripts | [UO.StopAllScripts](KO-API-UO-StopAllScripts) |
| PauseResumeScript | [UO.PauseResumeScript](KO-API-UO-PauseResumeScript) |
| Script State | [UO.GetScriptState](KO-API-UO-GetScriptState) |
| Script List | [UO.GetScriptsList](KO-API-UO-GetScriptsList) · [UO.GetScriptsCount](KO-API-UO-GetScriptsCount) |
| Script Name | [UO.GetScriptName](KO-API-UO-GetScriptName) · [UO.SetScriptName](KO-API-UO-SetScriptName) |
| Script Path | [UO.GetScriptPath](KO-API-UO-GetScriptPath) |
| CallSub | [UO.CallSub](KO-API-UO-CallSub) |
| SubExists | [UO.SubExists](KO-API-UO-SubExists) |
| Events | [UO.SetEvent](KO-API-UO-SetEvent) · [UO.SetEventProc](KO-API-UO-SetEventProc) |
| Timers | [UO.Timer](KO-API-UO-Timer) · UO.Wait |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](KO-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](KO-API-UO-SetPauseScriptOnDisconnectStatus) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 스크립트 수명주기

[UO.StartScript](KO-API-UO-StartScript) · [UO.StopScript](KO-API-UO-StopScript) · [UO.StopAllScripts](KO-API-UO-StopAllScripts) · [UO.PauseResumeScript](KO-API-UO-PauseResumeScript) · [UO.GetScriptName](KO-API-UO-GetScriptName) · [UO.SetScriptName](KO-API-UO-SetScriptName) · [UO.GetScriptPath](KO-API-UO-GetScriptPath) · [UO.GetScriptsCount](KO-API-UO-GetScriptsCount) · [UO.GetScriptsList](KO-API-UO-GetScriptsList) · [UO.GetScriptState](KO-API-UO-GetScriptState) · [UO.Exec](KO-API-UO-Exec) · [UO.Launch](KO-API-UO-Launch)

### 절차/이벤트

[UO.CallSub](KO-API-UO-CallSub) · [UO.SubExists](KO-API-UO-SubExists) · [UO.FunRunning](KO-API-UO-FunRunning) · [UO.Terminate](KO-API-UO-Terminate) · [UO.TerminateAll](KO-API-UO-TerminateAll) · [UO.SetEvent](KO-API-UO-SetEvent) · [UO.SetEventProc](KO-API-UO-SetEventProc)

### 타이머 / Waiting

UO.Wait · [UO.Waiting](KO-API-UO-Waiting) · [UO.Timer](KO-API-UO-Timer) · [UO.Time](KO-API-UO-Time) · [UO.Date](KO-API-UO-Date)

### Disconnect 행동

[UO.GetPauseScriptOnDisconnectStatus](KO-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](KO-API-UO-SetPauseScriptOnDisconnectStatus)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetScriptsList

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetScriptsList)

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### UO.TerminateAll

[매개변수, 결과 및 모든 시나리오](KO-API-UO-TerminateAll)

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

[Українська](UO-Topic-scripts-runtime) · [Русский](RU-UO-Topic-scripts-runtime) · [English](EN-UO-Topic-scripts-runtime) · [Deutsch](DE-UO-Topic-scripts-runtime) · [Français](FR-UO-Topic-scripts-runtime) · [Italiano](IT-UO-Topic-scripts-runtime) · [Español](ES-UO-Topic-scripts-runtime) · [繁體中文](ZH-TW-UO-Topic-scripts-runtime) · [日本語](JA-UO-Topic-scripts-runtime) · [한국어](KO-UO-Topic-scripts-runtime)

# Guiones y tiempo de ejecución

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Iniciar, pausar, detener scripts y procedimientos, información de instancia, eventos y esperar. Terminate y StopScript operan en diferentes niveles de ejecución.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| StartScript | [UO.StartScript](ES-API-UO-StartScript) |
| StopScript | [UO.StopScript](ES-API-UO-StopScript) |
| StopAllScripts | [UO.StopAllScripts](ES-API-UO-StopAllScripts) |
| PauseResumeScript | [UO.PauseResumeScript](ES-API-UO-PauseResumeScript) |
| Script State | [UO.GetScriptState](ES-API-UO-GetScriptState) |
| Script List | [UO.GetScriptsList](ES-API-UO-GetScriptsList) · [UO.GetScriptsCount](ES-API-UO-GetScriptsCount) |
| Script Name | [UO.GetScriptName](ES-API-UO-GetScriptName) · [UO.SetScriptName](ES-API-UO-SetScriptName) |
| Script Path | [UO.GetScriptPath](ES-API-UO-GetScriptPath) |
| CallSub | [UO.CallSub](ES-API-UO-CallSub) |
| SubExists | [UO.SubExists](ES-API-UO-SubExists) |
| Events | [UO.SetEvent](ES-API-UO-SetEvent) · [UO.SetEventProc](ES-API-UO-SetEventProc) |
| Timers | [UO.Timer](ES-API-UO-Timer) · UO.Wait |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](ES-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](ES-API-UO-SetPauseScriptOnDisconnectStatus) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Ciclo de vida del guión

[UO.StartScript](ES-API-UO-StartScript) · [UO.StopScript](ES-API-UO-StopScript) · [UO.StopAllScripts](ES-API-UO-StopAllScripts) · [UO.PauseResumeScript](ES-API-UO-PauseResumeScript) · [UO.GetScriptName](ES-API-UO-GetScriptName) · [UO.SetScriptName](ES-API-UO-SetScriptName) · [UO.GetScriptPath](ES-API-UO-GetScriptPath) · [UO.GetScriptsCount](ES-API-UO-GetScriptsCount) · [UO.GetScriptsList](ES-API-UO-GetScriptsList) · [UO.GetScriptState](ES-API-UO-GetScriptState) · [UO.Exec](ES-API-UO-Exec) · [UO.Launch](ES-API-UO-Launch)

### Trámites / Eventos

[UO.CallSub](ES-API-UO-CallSub) · [UO.SubExists](ES-API-UO-SubExists) · [UO.FunRunning](ES-API-UO-FunRunning) · [UO.Terminate](ES-API-UO-Terminate) · [UO.TerminateAll](ES-API-UO-TerminateAll) · [UO.SetEvent](ES-API-UO-SetEvent) · [UO.SetEventProc](ES-API-UO-SetEventProc)

### Temporizadores / Waiting

UO.Wait · [UO.Waiting](ES-API-UO-Waiting) · [UO.Timer](ES-API-UO-Timer) · [UO.Time](ES-API-UO-Time) · [UO.Date](ES-API-UO-Date)

### Disconnect Comportamiento

[UO.GetPauseScriptOnDisconnectStatus](ES-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](ES-API-UO-SetPauseScriptOnDisconnectStatus)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetScriptsList

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetScriptsList)

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### UO.TerminateAll

[Parámetros, resultado y todos los escenarios](ES-API-UO-TerminateAll)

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

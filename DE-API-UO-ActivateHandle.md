[Українська](API-UO-ActivateHandle) · [Русский](RU-API-UO-ActivateHandle) · [English](EN-API-UO-ActivateHandle) · [Deutsch](DE-API-UO-ActivateHandle) · [Français](FR-API-UO-ActivateHandle) · [Italiano](IT-API-UO-ActivateHandle) · [Español](ES-API-UO-ActivateHandle) · [繁體中文](ZH-TW-API-UO-ActivateHandle) · [日本語](JA-API-UO-ActivateHandle) · [한국어](KO-API-UO-ActivateHandle)

# UO.ActivateHandle

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ActivateHandle();
```

Fordert Windows/SDL auf, das aktuelle Clientfenster in den Vordergrund zu bringen. Es gibt keine Argumente oder Ergebnisse. Dies ist ein Fensterbefehl, kein Gegenstand, keine Fertigkeit oder Zielanwendung; Der tatsächliche Fokus hängt vom Fenstersystem ab.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

`void`. Der Aufruf fordert lediglich die Aktivierung des Fensters an; Es erkennt nicht an, dass das Fenstersystem es in den Vordergrund gebracht hat.

## Verhalten

- Der Client öffnet das Spielansichtsfenster über SDL. Der Befehl sendet kein Spielpaket und führt keine Aktion in der Welt aus. Ein minimiertes Fenster oder Einschränkungen des Fenstersystems können den tatsächlichen Fokus verhindern.
- RequireGameView erfordert Client.Game. Wenn das ClassicUO-Grafikfenster nicht geöffnet ist, löst Bridge InvalidOperationException aus. SDL_RaiseWindow fordert, dass ein vorhandenes Fenster geöffnet wird; Die Entscheidung über den Fokus bleibt dem Fenstersystem überlassen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird. - direktes Drehbuch

**Parameter und Ablauf:**

- Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird.

```csharp
UO.ActivateHandle();
```

### 2. Fordern Sie keinen Fensterfokus an, bevor Sie eine Verbindung zum Spiel herstellen. - Skriptfunktion

**Parameter und Ablauf:**

- Fordern Sie keinen Fensterfokus an, bevor Sie eine Verbindung zum Spiel herstellen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Wickeln Sie die Fensteraktion in eine wiederverwendbare Prozedur ein. - Skriptklasse

**Parameter und Ablauf:**

- Wickeln Sie die Fensteraktion in eine wiederverwendbare Prozedur ein.
- Führen Sie die Anforderung über ein Hilfsverfahren aus.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

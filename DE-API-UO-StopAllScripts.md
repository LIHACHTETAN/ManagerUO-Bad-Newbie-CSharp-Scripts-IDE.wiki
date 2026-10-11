[Українська](API-UO-StopAllScripts) · [Русский](RU-API-UO-StopAllScripts) · [English](EN-API-UO-StopAllScripts) · [Deutsch](DE-API-UO-StopAllScripts) · [Français](FR-API-UO-StopAllScripts) · [Italiano](IT-API-UO-StopAllScripts) · [Español](ES-API-UO-StopAllScripts) · [繁體中文](ZH-TW-API-UO-StopAllScripts) · [日本語](JA-API-UO-StopAllScripts) · [한국어](KO-API-UO-StopAllScripts)

# UO.StopAllScripts

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.StopAllScripts();
```

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert. Vergleichen Sie den Anruf nicht mit true/1. Überprüfen Sie den Zustand, indem Sie GetScriptState separat ablesen. Das Ergebnis einer solchen Ablesung ist 0 (kein Start), 1 (läuft), 2 (Pause).

## Verhalten

- Funktioniert nur mit Läufen der aktuellen Sitzung. Ein geöffneter Tab ohne Ausführung ist kein aktiver Start. Durch das Anhalten wird weder die Originaldatei gelöscht noch die Verbindung zum Server getrennt.
- Indizes sind dynamisch: Positionen können sich verschieben, nachdem ein weiterer Lauf abgeschlossen ist. Mehrere API-Aufrufe sind keine atomare Operation. Die Beispiele sind auf das Fehlen paralleler Änderungen an der Liste ausgelegt; Suchen Sie vor der Aktion erneut nach dem gewünschten Lauf und speichern Sie den Index nicht über UO.Wait.
- Es gibt keine Argumente. Laufende und angehaltene Prozeduren, ausstehende Abfragen und die Wiederholungswarteschlange werden abgebrochen. Auch das aufrufende Skript erhält eine Absage: Fügen Sie nach diesem Befehl nicht die erforderliche Speicherung/den Bericht ein. Andere Profile und Prozesse sind nicht betroffen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Unbedingter allgemeiner Stopp – direktes Skript

**Parameter und Ablauf:**

- Der Befehl enthält leere Klammern. Führen Sie vor dem Aufruf die gewünschte Speicherung durch. Auch der Controller selbst wird gestoppt.
- Indizes sind dynamisch: Positionen können sich verschieben, nachdem ein weiterer Lauf abgeschlossen ist. Mehrere API-Aufrufe sind keine atomare Operation. Die Beispiele sind auf das Fehlen paralleler Änderungen an der Liste ausgelegt; Suchen Sie vor der Aktion erneut nach dem gewünschten Lauf und speichern Sie den Index nicht über UO.Wait.

```csharp
UO.StopAllScripts();
```

### 2. Stoppen Sie beim Tod des Charakters – Skriptfunktion

**Parameter und Ablauf:**

- Connected prüft den Zugang zur Welt, Dead prüft den Tod. StopAllScripts wird nur aufgerufen, wenn beide Bedingungen erfüllt sind; Das Beispiel überprüft sie einmal.
- Indizes sind dynamisch: Positionen können sich verschieben, nachdem ein weiterer Lauf abgeschlossen ist. Mehrere API-Aufrufe sind keine atomare Operation. Die Beispiele sind auf das Fehlen paralleler Änderungen an der Liste ausgelegt; Suchen Sie vor der Aktion erneut nach dem gewünschten Lauf und speichern Sie den Index nicht über UO.Wait.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        if (Truth(UO.Dead()))
        {
            UO.StopAllScripts();
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Allgemeiner Stopp nach fünf Sekunden – Skriptklasse

**Parameter und Ablauf:**

- 5000 ist die Millisekunden in UO.Wait, nicht der StopAllScripts-Parameter. Eine manuelle oder automatische Pause des Controllers kann die Ausführung verzögern; Dies ist kein unabhängiger Timer.
- Indizes sind dynamisch: Positionen können sich verschieben, nachdem ein weiterer Lauf abgeschlossen ist. Mehrere API-Aufrufe sind keine atomare Operation. Die Beispiele sind auf das Fehlen paralleler Änderungen an der Liste ausgelegt; Suchen Sie vor der Aktion erneut nach dem gewünschten Lauf und speichern Sie den Index nicht über UO.Wait.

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
        var delayMs = 5000;
        UO.Wait(delayMs);
        UO.StopAllScripts();
        return null;
    }
}
```

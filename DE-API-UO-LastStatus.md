[Українська](API-UO-LastStatus) · [Русский](RU-API-UO-LastStatus) · [English](EN-API-UO-LastStatus) · [Deutsch](DE-API-UO-LastStatus) · [Français](FR-API-UO-LastStatus) · [Italiano](IT-API-UO-LastStatus) · [Español](ES-API-UO-LastStatus) · [繁體中文](ZH-TW-API-UO-LastStatus) · [日本語](JA-API-UO-LastStatus) · [한국어](KO-API-UO-LastStatus)

# UO.LastStatus

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.LastStatus();
```

Gibt serial des letzten Objekts zurück, für das der Client den Status akzeptiert hat.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int ist 32 Bit serial, nicht type und nicht das logische Ergebnis. 0: Noch kein akzeptierter Status oder die Welt wurde gelöscht. Das höchstwertige Bit bleibt erhalten; eine negative Zahl kann auch serial darstellen. Überprüfen Sie != 0, nicht > 0 und nicht == true.

## Verhalten

- Keine Parameter. Beim Lesen werden keine Pakete gesendet, kein Fenster geöffnet und es wird nicht auf eine Antwort gewartet. UO.GetStatus(id), RequestStats und UpdateObject fordern nur Daten an: Senden ändert sich nicht LastStatus.
- Das empfangene Paket 0x11 speichert serial und das vom Client bekannte X/Y zusammen in World für alle Skripte. Ein unbekanntes/zerstörtes Objekt und ein unvollständiges Basispaket ersetzen den Eintrag nicht. Nachfolgende Pakete anderer Objekte können es ersetzen.
- X/Y ist eine Momentaufnahme der Entität zum Zeitpunkt des Empfangs, nicht die aktuelle Position. Für mobile sind dies Weltzellen; Bei einem Gegenstand in einem Container könnten dies die Koordinaten des Inhalts sein. Das Statuspaket selbst übermittelt nicht X/Y. Das Verschieben/Entfernen eines Objekts nach dem Empfang verändert das Bild nicht; World.Clear setzt es zurück. Für die aktuellen Koordinaten eines vorhandenen Features verwenden Sie GetX/GetY.
- Einzelne Aufrufe bilden keinen atomaren Snapshot; Der Server kann den Datensatz zwischen ihnen aktualisieren. Die Gleichheit serial beweist keine neue Antwort speziell auf Ihre Frage. laststatus ohne Klammern ist ein integrierter Live-Wert, wenn das Skript ihn nicht mit einer Variablen überschrieben hat; UO.LastStatus() ist eine registrierte Funktion.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Letzten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- Der Wert wird einmal gelesen. Für serial behält HEX die praktische Hexadezimalschreibweise bei; für die Koordinate Convert.ToString gibt die Zahl aus. Der Aufruf wählt kein Objekt aus.

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Status abfragen und bekannte Daten auslesen – Script-Funktion

**Parameter und Ablauf:**

- Betreff – serial self. 500 ist eine Pause in Millisekunden, die nur als Beispiel ausgewählt wird. Eine Antwort ist nicht garantiert: Es wird der aktuelle Datensatz angezeigt, der alt bleiben oder zu einem anderen Objekt gehören könnte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständiger Helfer ReadSavedStatus – Skriptklasse

**Parameter und Ablauf:**

- expectedId - serial, gespeichert im Hauptmenü. Der Helfer wird unten vollständig definiert; -1 bedeutet, dass der ausgewählte Eintrag nicht mehr existiert und nicht das Ergebnis des Befehls selbst ist. Vorher/Nachher-Prüfung reduziert das Risiko der Vermischung von Objekten, garantiert jedoch keine Atomizität bei der Aktualisierung derselben serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

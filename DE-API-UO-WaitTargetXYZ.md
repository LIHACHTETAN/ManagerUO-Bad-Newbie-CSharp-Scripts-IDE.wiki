[Українська](API-UO-WaitTargetXYZ) · [Русский](RU-API-UO-WaitTargetXYZ) · [English](EN-API-UO-WaitTargetXYZ) · [Deutsch](DE-API-UO-WaitTargetXYZ) · [Français](FR-API-UO-WaitTargetXYZ) · [Italiano](IT-API-UO-WaitTargetXYZ) · [Español](ES-API-UO-WaitTargetXYZ) · [繁體中文](ZH-TW-API-UO-WaitTargetXYZ) · [日本語](JA-API-UO-WaitTargetXYZ) · [한국어](KO-API-UO-WaitTargetXYZ)

# UO.WaitTargetXYZ

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.WaitTargetXYZ(object? arg0, object? arg1, object? arg2);
```

Bereitet ein Koordinatenziel mit graphic=0 für die nächste Serversicht vor.

## Parameter

- `X` – Welt-X-Koordinate auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `x` – Welt-X-Koordinate auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `Y` – Welt-Y-Koordinate auf der aktuellen Karte, 0..65535.
- `y` – Welt-Y-Koordinate auf der aktuellen Karte, 0..65535.
- `Z` – Höhe des Spielpunkts, für ein Netzwerkziel verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.
- `z` – Höhe des Spielpunkts, für ein Netzwerkziel verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

## Verhalten

- Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.
- Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.
- CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.
- Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Geben Sie einen Punkt in der Welt an – direktes Skript

**Parameter und Ablauf:**

- X=1445, Y=1690, Z=0. Grafik entspricht 0.
- Die Antwort wird gesendet, wenn das Serverkoordinatenvisier erscheint.

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

### 2. Punkt unter Zeichen verwenden – Skriptfunktion

**Parameter und Ablauf:**

- X/Y/Z werden aus Ihrem eigenen Charakter gelesen.
- Dies ist ein Koordinatenziel, kein object-Ziel auf dem serial des Charakters. Für Letzteres benötigen Sie WaitTargetSelf.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

### 3. Tool Point vorbereiten – Skriptklasse

**Parameter und Ablauf:**

- Ersetzen Sie die Koordinaten durch den Extraktionspunkt. UseType sucht im Rucksack nach einer Schaufel type=0x0F39 beliebiger Farbe.
- Wenn kein geeignetes Werkzeug verfügbar ist, entfernen Sie das Präparat über CancelWaitTarget, bevor Sie mit einer anderen Aktion fortfahren.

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
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```

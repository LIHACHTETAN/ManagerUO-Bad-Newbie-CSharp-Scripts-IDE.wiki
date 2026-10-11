[Українська](API-UO-WaitTargetTile) · [Русский](RU-API-UO-WaitTargetTile) · [English](EN-API-UO-WaitTargetTile) · [Deutsch](DE-API-UO-WaitTargetTile) · [Français](FR-API-UO-WaitTargetTile) · [Italiano](IT-API-UO-WaitTargetTile) · [Español](ES-API-UO-WaitTargetTile) · [繁體中文](ZH-TW-API-UO-WaitTargetTile) · [日本語](JA-API-UO-WaitTargetTile) · [한국어](KO-API-UO-WaitTargetTile)

# UO.WaitTargetTile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.WaitTargetTile(object? arg0);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

Bereitet ein Koordinatenziel mit optionalen Kachelgrafiken vor.

## Parameter

- `selector` – Nur in Ein-Argument-Form: die Zeichenfolge „lasttile“, die den gespeicherten Punkt wiederholt.
- `type` – Grafik/type Kachel, 0..65535, nicht serial. Null gibt ein Koordinatenziel ohne angegebene Grafik an. Präsens in Form mit vier Argumenten; in der Form x/y/z ist gleich 0.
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

### 1. Koordinaten ohne graphic - direktes Skript

**Parameter und Ablauf:**

- x=1445, y=1690, z=0; das fehlende type ist gleich 0.
- Das ist der Sinn der Welt. Der Befehl bewegt den Charakter nicht und platziert den Gegenstand nicht im Gump.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

### 2. Geben Sie die Kachel-Skriptfunktion graphic explizit an

**Parameter und Ablauf:**

- type=0x0CCA – Beispiel für Grafiken; Verwenden Sie das echte type der ausgewählten Kachel. x/y/z ist seine Weltposition.
- Grafik und Koordinaten müssen das gewünschte Kartenobjekt beschreiben; Der Server prüft die Gültigkeit des Ziels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

### 3. Wiederholen Sie den gespeicherten Punkt des letzten Ziels – Skriptklasse

**Parameter und Ablauf:**

- Der Selektor erlaubt nur die Zeichenfolge „lasttile“, wobei die Groß-/Kleinschreibung nicht beachtet wird. Eine andere Zeichenfolge oder Zahl in Ein-Argument-Form verursacht einen Fehler.
- Es werden die letzten Felder der Kachel in TargetManager verwendet. Vor der ersten Wahl können sie Null sein: Wählen Sie zunächst den gewünschten Punkt im Spiel aus. Mit drei oder vier Argumenten können Sie es explizit festlegen.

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```

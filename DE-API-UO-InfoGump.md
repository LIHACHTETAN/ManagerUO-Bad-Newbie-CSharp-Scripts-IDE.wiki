[Українська](API-UO-InfoGump) · [Русский](RU-API-UO-InfoGump) · [English](EN-API-UO-InfoGump) · [Deutsch](DE-API-UO-InfoGump) · [Français](FR-API-UO-InfoGump) · [Italiano](IT-API-UO-InfoGump) · [Español](ES-API-UO-InfoGump) · [繁體中文](ZH-TW-API-UO-InfoGump) · [日本語](JA-API-UO-InfoGump) · [한국어](KO-API-UO-InfoGump)

# UO.InfoGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.InfoGump();
void UO.InfoGump(object? arg0);
```

Öffnet einen detaillierten Textinspektor des Server-Gumps.

## Parameter

- `gump` – Optionaler Fensterwähler. int oder numerische Zeichenfolge: Sucht zuerst nach einer genauen GumpID/serial-Übereinstimmung, dann nach dem Index mit 0. -1 ist der Gump, der von diesem Skript ausgewählt wird, und wenn er nicht vorhanden ist, der letzte in der aktuellen Liste. Andere negative int behalten das 32-Bit ID. Dies ist ein Selektor, im Gegensatz zum strikten GumpIndex in NumGump*.

## Rückgabewert

void – gibt nichts zurück. Das Ergebnis sollte nicht als Bestätigung des Servers oder bool interpretiert werden.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Der Inspektor zeigt serial/GumpID, Position, Abmessungen, Seiten, Schaltflächen und deren Schaltflächen-ID, Schalter, Eingabefelder und Kontrollbaum. Text kann ausgewählt und kopiert werden.
- InfoGump ohne Argumente verwendet das ausgewählte/letzte Fenster. InfoGumps ohne Argumente zeigt die Tabelle der Indizes und ID aller Fenster. Das Argument für beide Befehle öffnet einen detaillierten Inspektor eines Fensters.
- Durch Öffnen des detaillierten Inspektors wird der untersuchte Zahn für SendGumpSelect (buttonId) ausgewählt. Wenn kein Fenster vorhanden ist, wird eine Meldung angezeigt. Dies gibt keinen bool zurück.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Inspektor öffnen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente: InfoGump zeigt das ausgewählte/letzte Fenster, InfoGumps zeigt die Liste der Fenster.

```csharp
UO.InfoGump();
```

### 2. Entdecken Sie spezifische ID - Skriptfunktionen

**Parameter und Ablauf:**

- 0x87654321 ist ein Beispiel für ID mit dem höchstwertigen Bit. Es wird genau verglichen und nicht durch das letzte Fenster ersetzt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGump(0x87654321);
    return null;
}
```

### 3. Sehen Sie sich die Liste und dann ein bestimmtes Fenster an – eine Skriptklasse

**Parameter und Ablauf:**

- Beim ersten Aufruf wird die Liste angezeigt. Anschließend wird die GumpID des ersten Fensters gelesen und der Detailinspektor geöffnet; Wenn ID gleich sind, wird die erste Übereinstimmung ausgewählt.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

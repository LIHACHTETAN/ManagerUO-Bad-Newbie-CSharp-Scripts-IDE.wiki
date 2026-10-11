[Українська](API-UO-Grab) · [Русский](RU-API-UO-Grab) · [English](EN-API-UO-Grab) · [Deutsch](DE-API-UO-Grab) · [Français](FR-API-UO-Grab) · [Italiano](IT-API-UO-Grab) · [Español](ES-API-UO-Grab) · [繁體中文](ZH-TW-API-UO-Grab) · [日本語](JA-API-UO-Grab) · [한국어](KO-API-UO-Grab)

# UO.Grab

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.

## Parameter

- `id` – Seriennummer/Alias ​​des Artikels. Ohne Argumente beginnt die interaktive Auswahl; mit einem Argument genau 1 wird die Einheit dieses Items übernommen.
- `item` – Seriennummer/Alias ​​des Artikels. Ohne Argumente beginnt die interaktive Auswahl; mit einem Argument genau 1 wird die Einheit dieses Items übernommen.
- `ObjID` – Seriennummer/Alias ​​des Artikels. Ohne Argumente beginnt die interaktive Auswahl; mit einem Argument genau 1 wird die Einheit dieses Items übernommen.
- `amount` – In den Formen 2..4 – Menge als erstes Argument, dann Artikel. 0 bedeutet den gesamten Stapel gemäß den Regeln MoveItem; Ändern Sie die Bestellung nicht mit dem Grab(item)-Formular.
- `Count` – In den Formen 2..4 – Menge als erstes Argument, dann Artikel. 0 bedeutet den gesamten Stapel gemäß den Regeln MoveItem; Ändern Sie die Bestellung nicht mit dem Grab(item)-Formular.
- `container` – Nur Formen 3/4: Explizite Zuordnung. Ohne es - Zustand.ReceivingContainer, wenn >0, sonst backpack. Die Zeilen self/my/backpack im Ziel bedeuten Rucksack; ground - Boden.
- Nur Form `timeout` - 4, Millisekunden. Wird an CompactMoveItem gesendet und wartet auf Bestätigung; Koordinaten ground werden von self übernommen, Container - 0xFFFF/0xFFFF/0.

## Rückgabewert

Numerisches Flag int: 1 – interaktive Auswahl akzeptiert oder Übertragung akzeptiert/bestätigt gemäß der ausgewählten Form; 0 – Fehler/kein passender Artikel. Ein Ergebnis ohne Argument bedeutet nicht, dass das Element bereits übertragen wurde.

## Verhalten

- CompactGrab behält die historische Form Grab(item)=1 Einheit. Formulare ohne Timeout verwenden CompactMoveItem, ohne eine Bestätigungswartezeit zu erzwingen; Das Formular mit Timeout gibt UO.Wait=true an.
- Serielles 0 ergibt sofort 0. Nicht aufgelöste/unangemessene Objekte werden von MoveItem weiter geprüft. Serverregeln, Stapelmenge und aktueller Container beeinflussen das Ergebnis. Drei/vier Argumente sind keine Drop-Koordinaten.
- amount<=0 fordert den gesamten Stapel an. In einem Formular mit Timeout wird eine negative Pause zu 0, es wird jedoch mindestens eine lokale Prüfung durchgeführt; zwischen den Kontrollen UO.Wait(10). Eine teilweise Übertragung wird durch eine Verringerung der Anfangsmenge bestätigt, eine vollständige Übertragung wird durch die Zuordnung und für ground X/Y/Z bestätigt. Dies ist eine Beobachtung des Zustands der Welt, keine neue Protokollantwort auf die ID-Anfrage; ein bereits geeigneter Zustand kann sofort 1 geben. Timeout gibt 0 aus, obwohl die Anfrage möglicherweise bereits gesendet wurde.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- CompactGrab behält die historische Form Grab(item)=1 Einheit. Formulare ohne Timeout verwenden CompactMoveItem, ohne eine Bestätigungswartezeit zu erzwingen; Das Formular mit Timeout gibt UO.Wait=true an.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Serielles 0 ergibt sofort 0. Nicht aufgelöste/unangemessene Objekte werden von MoveItem weiter geprüft. Serverregeln, Stapelmenge und aktueller Container beeinflussen das Ergebnis. Drei/vier Argumente sind keine Drop-Koordinaten.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

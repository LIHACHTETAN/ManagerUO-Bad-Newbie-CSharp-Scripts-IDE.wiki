[Українська](API-UO-SetCatchBag) · [Русский](RU-API-UO-SetCatchBag) · [English](EN-API-UO-SetCatchBag) · [Deutsch](DE-API-UO-SetCatchBag) · [Français](FR-API-UO-SetCatchBag) · [Italiano](IT-API-UO-SetCatchBag) · [Español](ES-API-UO-SetCatchBag) · [繁體中文](ZH-TW-API-UO-SetCatchBag) · [日本語](JA-API-UO-SetCatchBag) · [한국어](KO-API-UO-SetCatchBag)

# UO.SetCatchBag

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? arg0);
```

## Parameter

- `container` – Seriennummer des Containers, sein gespeicherter Name, „backpack“ oder „my“. 0 hebt die Zuweisung auf. Ohne Argumente wird lastobject verwendet – das zuletzt angewendete Objekt, nicht zurückgesetzt. Wenn sich der Name nicht in ein positives serial auflöst, wird die Zuweisung entfernt. Die Installation selbst prüft nicht die Serververfügbarkeit und Eignung des Objekts für die Migration.

## Rückgabewert

void: Kein Rückgabewert. Sie können var result = UO.SetCatchBag(...) nicht verwenden, wenn UO.SetCatchBag(...), oder die Zahl 1 als Bestätigung erwarten. Die eigentliche Bewegung wird durch einen separaten Befehl ausgeführt, beispielsweise Grab.

## Verhalten

- UO.SetCatchBag() und UO.SetReceivingContainer() haben unterschiedliche Formwerte ohne Argumente: Der erste übernimmt lastobject, der zweite setzt den Container zurück.
- Explizites Zurücksetzen: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() oder UO.SetCatchBag(0). Nach dem Reset nutzt Grab seinen Rucksack ohne gesonderte Zuweisung.
- Die Einstellung serial bedeutet nicht, dass der Server die Platzierung des Artikels dort zulässt. Bei der eigentlichen Übertragung werden Entfernung, Existenz und Verfügbarkeit geprüft.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Weisen Sie Ihren Rucksack explizit zu – direktes Skript

**Parameter und Ablauf:**

- Der einzelne Containerparameter erhält die Zeichenfolge „backpack“. Runtime ermöglicht es in serial Ihres Rucksacks.
- Der Aufruf wird in eine separate Zeile ohne var-Ergebnis geschrieben, da er Unit zurückgibt. Die Meldung Print beschreibt die Einstellung und bestätigt nicht die Übertragung des Artikels.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

### 2. Zuletzt verwendeten Container auswählen – Skriptfunktion

**Parameter und Ablauf:**

- Diese Überladung hat keine Parameter: Intern wird der Name lastobject verwendet.
- Leere Klammern bedeuten kein Zurücksetzen. Wählen Sie einfach per Doppelklick den passenden Container vorab aus. Die Verfügbarkeit von Taschen für den tatsächlichen Transport hängt vom aktuellen Stand des Spiels ab.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

### 3. Legen Sie einen bestimmten serial fest und geben Sie dann das Standardziel zurück – die Skriptklasse

**Parameter und Ablauf:**

- Beim ersten Aufruf enthält „container=bag“ den Hex-String „serial“. 0x40001234 ist ein Beispiel, Sie müssen es durch Ihren eigenen Wert ersetzen.
- Im zweiten Aufruf hebt container=0 die Zuweisung auf. Die folgenden Grab ohne expliziten Container verwenden einen Rucksack.
- Der Reset befindet sich nach dem vorgesehenen Carry-Block. Setzen und Zurücksetzen geben kein Ergebnis zurück und verschieben keine Elemente von selbst.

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```

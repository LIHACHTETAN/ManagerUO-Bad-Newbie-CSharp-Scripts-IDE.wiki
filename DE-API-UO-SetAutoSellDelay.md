[Українська](API-UO-SetAutoSellDelay) · [Русский](RU-API-UO-SetAutoSellDelay) · [English](EN-API-UO-SetAutoSellDelay) · [Deutsch](DE-API-UO-SetAutoSellDelay) · [Français](FR-API-UO-SetAutoSellDelay) · [Italiano](IT-API-UO-SetAutoSellDelay) · [Español](ES-API-UO-SetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-SetAutoSellDelay) · [日本語](JA-API-UO-SetAutoSellDelay) · [한국어](KO-API-UO-SetAutoSellDelay)

# UO.SetAutoSellDelay

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetAutoSellDelay(object? arg0);
```

Legt die automatische Verkaufsverzögerung fest und speichert das aktuelle Profil.

## Parameter

- `Value` – Erforderliche Anzahl von Millisekunden. Ein negativer Wert ist auf 0 begrenzt, ein Wert größer als 65535 ist auf die Zahl 65535 begrenzt. 0 deaktiviert die zusätzliche Verzögerung, deaktiviert jedoch nicht den automatischen Handel selbst.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie als separate Leitung auf und lesen Sie dann mit GetAutoSellDelay() die wirksame Einstellung ab. Wenn kein Profil vorhanden ist, speichert der Setter nichts; Der Getter gibt in diesem Zustand standardmäßig 3 ms aus.

## Verhalten

- Die Einstellung gilt allgemein für das aktuelle Profil: Änderungen in einem anderen Skript oder UI sind beim nächsten Lesen sichtbar. Null ist eine gültige Einstellung, kein Zeichen fehlender Daten und kein Grund, den alten Skript-Cache zurückzugeben.
- Der Standardwert ist 3 ms. Nach dem Senden einer automatischen Operation legt der Manager die Zeit für die nächste erlaubte Operation fest. Früher eingetroffene Lieferantenlisten werden von diesem Durchlauf nicht verarbeitet; Der Getter löst keine Wartezeit aus und sendet selbst keinen Kauf/Verkauf.
- Hierbei handelt es sich nicht um Verzögerungs-MassMove, Drag/Drop oder manuellen Handel. Der neue Wert wird bei der Planung der nächsten Verzögerung angewendet; das bereits zugeordnete Moment wird nicht neu berechnet.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Intervall 350 ms einstellen – direktes Skript

**Parameter und Ablauf:**

- Wert=350 – Millisekunden zwischen zulässigen automatischen Vorgängen.
- Die Einstellung wird im aktuellen Profil gespeichert und ist für andere Skripte sichtbar.

```csharp
UO.SetAutoSellDelay(350);
UO.Print(Convert.ToString(UO.GetAutoSellDelay()));
```

### 2. Zusätzliche Verzögerung entfernen – Skriptfunktion

**Parameter und Ablauf:**

- Value=0 hat eine eigenständige Bedeutung; wird nicht durch den vorherigen Wert ungleich Null ersetzt.
- Lediglich die Verzögerung ändert sich. Regeln, Listen und eine allgemeine automatische Handelsumschaltung werden separat festgelegt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(0);
    var actual = UO.GetAutoSellDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Berechneten Wert anwenden – Skriptklasse

**Parameter und Ablauf:**

- request=70000 überschreitet das Maximum. Applied liest das Profil nach Setter-Einschränkungen.
- Wenn das Profil geladen wird, ist das Ergebnis 65535. Um zur Standardverzögerung zurückzukehren, rufen Sie den Setter explizit mit 3 auf.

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
        var requested = 70000;
        UO.SetAutoSellDelay(requested);
        var applied = UO.GetAutoSellDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```

[Українська](API-UO-Equipt-Integer) · [Русский](RU-API-UO-Equipt-Integer) · [English](EN-API-UO-Equipt-Integer) · [Deutsch](DE-API-UO-Equipt-Integer) · [Français](FR-API-UO-Equipt-Integer) · [Italiano](IT-API-UO-Equipt-Integer) · [Español](ES-API-UO-Equipt-Integer) · [繁體中文](ZH-TW-API-UO-Equipt-Integer) · [日本語](JA-API-UO-Equipt-Integer) · [한국어](KO-API-UO-Equipt-Integer)

# UO.Equipt

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Equipt(object? arg0, object? arg1);
```

## Parameter

- `arg0` / Schicht – Ganzzahl der Ausrüstungsschicht. Rechte Hand – 1, linke Hand – 2. Wählen Sie einen echten Gegenstandsplatz.
- `arg1` / type – ein ganzes graphic eines Gegenstands, zum Beispiel 0x0F51 für einen Dolch. Das ist nicht serial. Sucht nach hue im geladenen Inhalt des Rucksacks und in verschachtelten Containern.

## Rückgabewert

Dieses C#-Formular gibt int zurück: 1, wenn der Kunde die Outfit-Anfrage akzeptiert hat, andernfalls 0. Übergeben Sie zwei ganze Zahlen (Schichtnummer und graphic); String-Werte wählen einen anderen Laufzeitvertrag aus und sind für diese Form nicht geeignet. Der Anruf wartet nicht auf die Bestätigung des Servers. Verwenden Sie für einen String-Layer-Namen [UO.EquipT](DE-API-UO-EquipT), was void zurückgibt.

## Verhalten

- Beide Argumente sind erforderlich. Zuerst sucht FindType nach einem Gegenstand im Rucksack, dann prüft Equip dessen Eignung. Die Suche aktualisiert die Gesamtergebnisse FindItem/FindCount/GetFoundItems. Bei mehreren Treffern wird das erste für die Suche geeignete Element ausgewählt; Es gibt keine separate Auswahl für Qualität, hue oder Namen.
- Der Kunde überprüft die tragbare Flagge, die tatsächliche Schicht des Artikels (1..29) und die Fähigkeit, ihn anzuheben. Der Artikel muss geladen sein. Darüber hinaus entscheidet der Server, ob es getragen werden darf; Eine akzeptierte lokale Anfrage ist kein Erfolg.
- Wenn ein Artikel fehlt, zeigt das null-Formular die Meldung „Kein Artikel gefunden“ an; Die numerische Form gibt 0 zurück. Wenn Sie einen bestimmten Artikel nach Farbe/serial auswählen müssen, verwenden Sie separate FindType und Equip. [UO.Equip](DE-API-UO-Equip) nimmt ID des gefundenen Gegenstands.
- Während Sie auf eine Antwort warten, starten Sie nicht gleichzeitig eine weitere Artikelübertragung. Überprüfen Sie die Ebenenänderungen, anstatt die Aktion endlos zu wiederholen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Fordern Sie Dolchausrüstung per graphic an – direktes Skript

**Parameter und Ablauf:**

- Beide Argumente sind ganze Zahlen: Schicht 1 und graphic des Dolches. Der Wert 1 bestätigt, dass die Anfrage vom Client und nicht vom Server angenommen wurde.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

### 2. Slot nach Anfrage prüfen – Script-Funktion

**Parameter und Ablauf:**

- Warten ist kein Ersatz für die Überprüfung: Es wird das tatsächliche Ding auf der Ebene gelesen. Das Skript wiederholt die Übertragung nicht endlos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

### 3. Nur tragen, wenn der benötigte Artikel nicht verfügbar ist – Szenarioklasse

**Parameter und Ablauf:**

- Zunächst wird die aktuelle Ausrüstung überprüft; Nach einer Anfrage ist die Verifizierung auf zwanzig Versuche begrenzt.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```

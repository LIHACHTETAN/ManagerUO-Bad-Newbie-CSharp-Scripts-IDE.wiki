[Українська](API-UO-Dismount) · [Русский](RU-API-UO-Dismount) · [English](EN-API-UO-Dismount) · [Deutsch](DE-API-UO-Dismount) · [Français](FR-API-UO-Dismount) · [Italiano](IT-API-UO-Dismount) · [Español](ES-API-UO-Dismount) · [繁體中文](ZH-TW-API-UO-Dismount) · [日本語](JA-API-UO-Dismount) · [한국어](KO-API-UO-Dismount)

# UO.Dismount

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Dismount();
```

Fordert das Absteigen an, wenn der Charakter derzeit bestiegen ist.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie als separate Leitung auf, vergleichen Sie das Ergebnis nicht mit 1/true. Überprüfen Sie die 25-Ebene, nachdem der Server antwortet.

## Verhalten

- Der Befehl sendet eine Anfrage zur Verwendung des Protokollobjekts UO (0x06) ohne Mausemulation. Es umgeht den üblichen double-Klick-Handler der Schnittstelle: Im Kriegsmodus wird die Anfrage nicht durch einen Angriff ersetzt.
- Der Zustand der Halterung wird aus dem Layer 25 gelesen. Es ändert sich nach den Serverdaten; Die Rückkehr vom Kommando bestätigt nicht den Abschluss der Landung/des Absteigens.
- Wiederholte Mount-/Dismount-Anfragen werden vorübergehend zusammengeführt: Es wird keine neue Anfrage gesendet, bis ein Layer-Wechsel, ein Zeichenwechsel oder 5 Sekunden vergangen sind. Dies schützt vor Duplikaten zwischen Skripten.
- Wenn der Charakter abwesend, nicht im Spiel oder wegen eines toten Charakters ist, wird die Anfrage nicht gesendet. Die endgültigen Regeln für Eigentum, Verfügbarkeit und Sitzplätze werden vom Server festgelegt.
- Wenn die Ebene 25 leer ist, erfolgt keine Eingabeaufforderung und Paperdoll wird nicht geöffnet. Ein Serviceboot-Gegenstand mit graphic 0x3E96 zählt nicht als normales Reittier für dieses Team.
- UO.Exec("dismount") ruft denselben Handler auf und verwendet denselben Wiedergabeschutz. Sie können in der Dismount-Zeile keine Parameter übergeben: Ein zusätzliches Argument verursacht einen Fehler und sendet die Anfrage nicht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Abstieg anfordern – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Parameter. Es gibt auch keinen Rückgabewert.

```csharp
UO.Dismount();
```

### 2. Vor der Anforderung prüfen, ob ein gemountetes Element vorhanden ist – Skriptfunktion

**Parameter und Ablauf:**

- geritten – ID des Ebenenelements, nicht das Ziel für den erneuten Aufruf von Mount. Dismount benötigt keine Argumente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ridden = UO.ObjAtLayer(25);
    if (Truth(ridden == 0))
    {
        UO.Print("No loaded mount layer");
        return null;
    }

    UO.Print("Mounted item ID: " + Convert.ToString(ridden));
    UO.Dismount();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vervollständigen Sie die Wartefunktion für leere Ebenen – Skriptklasse

**Parameter und Ablauf:**

- Der Helfer gibt „true“ zurück, wenn die Ebene bereits leer ist oder innerhalb der Erwartung leer wurde. Es wird nicht mehr als eine Anfrage gesendet.
- Dies ist eine Überprüfung des Client-Status nach der Serverantwort, nicht des Rückgabewerts von UO.Dismount.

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
        var dismounted = await TryDismount();
        UO.Print("Mount layer empty: " + Convert.ToString(dismounted));
        return null;
    }

    async Task<dynamic> TryDismount()
    {
        if (Truth(UO.ObjAtLayer(25) == 0))
        {
            return true;
        }

        UO.Dismount();
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) == 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

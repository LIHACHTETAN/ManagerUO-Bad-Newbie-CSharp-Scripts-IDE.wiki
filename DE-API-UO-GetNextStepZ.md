[Українська](API-UO-GetNextStepZ) · [Русский](RU-API-UO-GetNextStepZ) · [English](EN-API-UO-GetNextStepZ) · [Deutsch](DE-API-UO-GetNextStepZ) · [Français](FR-API-UO-GetNextStepZ) · [Italiano](IT-API-UO-GetNextStepZ) · [Español](ES-API-UO-GetNextStepZ) · [繁體中文](ZH-TW-API-UO-GetNextStepZ) · [日本語](JA-API-UO-GetNextStepZ) · [한국어](KO-API-UO-GetNextStepZ)

# UO.GetNextStepZ

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Berechnet die geschätzte Höhe der nächsten Stufe in der angegebenen Richtung.

## Parameter

- `CurrX` – Anfangswelt X, normalerweise UO.GetX().
- `CurrY` – Anfangswelt Y, normalerweise UO.GetY().
- `DestX` – X-Ziel. Um einen bestimmten Schritt zu überprüfen, übergeben Sie eine angrenzende Zelle.
- `DestY` – Y-Ziel; Zusammen mit DestX legt es die Richtung eines Schritts fest und nicht die gesamte Route.
- `WorldNum` – Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.
- `CurrZ` – Anfangshöhe Z, normalerweise UO.GetZ(); Die geometrische Berechnung verwendet den Bereich -128..127.

## Rückgabewert

int – berechnetes Z des nächsten Schritts; 0 und negative Zahlen sind gültige Höhen. Wenn ein Charakter oder eine andere Karte 0 deaktiviert ist. Die Methode gibt die Z-Komponente der Prüfung zurück, auch wenn diese fehlschlägt; Die Nummer selbst ist keine Bestätigung der Passage. Für Flagge und Höhe zusammen verwenden Sie IsWorldCellPassable und lesen Sie [0]/[1].

## Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder ein Ziel aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flaggen und Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.
- Die Berechnung macht keinen Schritt und öffnet keine Tür. Es prüft die lokale Geometrie; Der Server kann die tatsächliche Bewegung ablehnen. Wenn die Brücke Z nicht zurückgibt, wird CurrZ verwendet.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Finden Sie die geschätzte Höhe der östlichen Stufe heraus – direktes Skript

**Parameter und Ablauf:**

- Sechs Parameter: Original X/Y, angrenzendes X/Y, Karte und Original Z. nextZ ist die Höhe, nicht true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

### 2. Reise von der tatsächlichen Höhe trennen 0 – Skriptfunktion

**Parameter und Ablauf:**

- Der Anruf erfolgt nur, wenn eine bekannte Verbindung besteht. Zwischen Prüfen und Lesen kann die Verbindung verloren gehen; Z=0 ist immer noch kein Erfolgscode.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Überprüfen Sie den nächsten Schritt aus der aktuellen Höhe – Skriptklasse

**Parameter und Ablauf:**

- Die Koordinaten der Quell- und Zielzellen werden getrennt übertragen. Das Ergebnis ist die erwartete Höhe, auch bei Hindernissen; Das Pass-Flag ergibt separat IsWorldCellPassable.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```

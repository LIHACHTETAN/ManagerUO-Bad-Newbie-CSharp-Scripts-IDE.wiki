[Українська](API-UO-GetMobile) · [Русский](RU-API-UO-GetMobile) · [English](EN-API-UO-GetMobile) · [Deutsch](DE-API-UO-GetMobile) · [Français](FR-API-UO-GetMobile) · [Italiano](IT-API-UO-GetMobile) · [Español](ES-API-UO-GetMobile) · [繁體中文](ZH-TW-API-UO-GetMobile) · [日本語](JA-API-UO-GetMobile) · [한국어](KO-API-UO-GetMobile)

# UO.GetMobile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetMobile(object? arg0);
```

Erfasst nacheinander einen kompakten Datensatz der Eigenschaften ID.

## Parameter

- `ID` – Seriell/ID eines bestimmten Objekts: int, Dezimal-/Hex-Zeichenfolge oder Set-Alias ​​self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type.

## Rückgabewert

Array von 9-Feldern: [0] int serial, [1] string Name, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int Bekanntheit, [8] int Richtung 0..7. Für das unbekannte ID verfügt das Array auch über 9-Felder: Das übergebene ID wird gespeichert, der Name ist leer, die nicht verfügbaren numerischen Eigenschaften sind 0. Dies ist kein vollständiger Pascal-Datensatz von TMobile.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Das Vorhandensein von neun Feldern bestätigt nicht die Existenz des Charakters; Verwenden Sie Exists. Der Befehl selbst prüft nicht, ob ID zu Mobile gehört. Der Name/die Koordinaten und die Nullzeicheneigenschaften des Elements können zurückgegeben werden.
- HP/MaxHP eines anderen Charakters hängt von der vom Server gesendeten Skala ab. Z ist die Höhe, nicht die Ausrüstungsebene.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesen Sie den Namen und die Gesundheit Ihres Charakters – direktes Skript

**Parameter und Ablauf:**

- ID=self. [1] ist der Name, [5]/[6] sind der aktuelle und maximale HP, nicht Mana.
- Das Array verfügt über feste neun Felder. Leerer Name und 0/0 sind vor Eintritt in die Welt möglich.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

### 2. Lesen Sie die Koordinaten des ausgewählten Zeichens – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget sollte auf den Charakter zeigen. [2]/[3]/[4] – X/Y/Z der Welt.
- Zunächst wird die Anwesenheit des Objekts überprüft. Wenn es sich bei dem Ziel um einen Gegenstand im Beutel handelt, beziehen sich die Koordinaten auf dessen Zahnfleisch.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Überprüfen Sie den Status der ausgewählten Mobile – Skriptklasse

**Parameter und Ablauf:**

- [7] – Bedeutung von Bekanntheit, [8] – Richtung 0..7. Kein Feld ist type.
- Der Befehl liest bekannte Daten, steuert den Charakter nicht und wechselt nicht den Kampfmodus.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

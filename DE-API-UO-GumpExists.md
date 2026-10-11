[Українська](API-UO-GumpExists) · [Русский](RU-API-UO-GumpExists) · [English](EN-API-UO-GumpExists) · [Deutsch](DE-API-UO-GumpExists) · [Français](FR-API-UO-GumpExists) · [Italiano](IT-API-UO-GumpExists) · [Español](ES-API-UO-GumpExists) · [繁體中文](ZH-TW-API-UO-GumpExists) · [日本語](JA-API-UO-GumpExists) · [한국어](KO-API-UO-GumpExists)

# UO.GumpExists

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GumpExists(object? arg0);
int UO.GumpExists(object? arg0, object? arg1);
```

Überprüft das Vorhandensein eines Server-Gump mithilfe eines Selektors oder des genauen Paares serial/GumpID.

## Parameter

- `id` – Ein-Argument-Formular: numerisch serial, GumpID oder Index mit 0. -1 wählt hier nicht den letzten Gump aus.
- `firstId` – Form mit zwei Argumenten: numerisches 32-Bit serial, einschließlich negatives int mit höchstwertigem Bit.
- `secondId` – Zwei-Argument-Form: genaue 32-Bit-GumpID. 0 ist eine exakte Zahl, kein Platzhalter. Nur -1 schaltet zurück zur Ein-Argument-Prüfung von firstId als serial/GumpID/index.

## Rückgabewert

int - 1, wenn das entsprechende Fenster jetzt existiert; 0 sonst. Gibt keinen Index, serial oder Anzahl der Übereinstimmungen zurück.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Die Prüfung wählt kein Fenster aus und reserviert es nicht. Das Paar ID wird als Ganzes geprüft; ID mit dem höchstwertigen Bit deaktiviert den Filter nicht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Bekanntes ID prüfen – Direktskript

**Parameter und Ablauf:**

- 0x87654321 – die gewünschte GumpID oder serial. Ein Argument unterscheidet nicht zwischen diesen Leerzeichen ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

### 2. Genaues Paar prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Die erste Zahl ist serial, die zweite ist GumpID. Beide sind im vorzeichenbehafteten int negativ, aber der Vergleich behält alle 32-Bits bei.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Überprüfen Sie „Gespeicherte Bezeichner – Skriptklasse“.

**Parameter und Ablauf:**

- info[0]/info[1] gehören zum selben Bild. exist=1 bedeutet, dass das Paar jetzt existiert; Ein erneut geöffnetes Fenster mit demselben Paar unterscheidet sich nicht vom vorherigen.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

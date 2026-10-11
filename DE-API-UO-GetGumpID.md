[Українська](API-UO-GetGumpID) · [Русский](RU-API-UO-GetGumpID) · [English](EN-API-UO-GetGumpID) · [Deutsch](DE-API-UO-GetGumpID) · [Français](FR-API-UO-GetGumpID) · [Italiano](IT-API-UO-GetGumpID) · [Español](ES-API-UO-GetGumpID) · [繁體中文](ZH-TW-API-UO-GetGumpID) · [日本語](JA-API-UO-GetGumpID) · [한국어](KO-API-UO-GetGumpID)

# UO.GetGumpID

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetGumpID(object? arg0);
```

Liest die GumpID-Fenstertyp-ID aus dem Gump-Index des Servers.

## Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

## Rückgabewert

int – 32-Bit-Fenstertyp-ID GumpID. 0 ist ein ungültiger Index (serial=0 kann auch im Fenster selbst vorhanden sein). Wenn das höchstwertige Bit gesetzt ist, ist int negativ: Verwenden Sie Hex(Wert) zur Anzeige. Dies ist kein type eines Themas oder ein Index.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Verwenden Sie für ein übereinstimmendes serial/GumpID-Paar ein GetGumpInfo: die Felder info[0] und info[1].

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. ID im Hexadezimalformat anzeigen – direktes Skript

**Parameter und Ablauf:**

- 0 ist der erste Index der Serverliste. Hex speichert die Bitdarstellung des negativen int.

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Checklistengrenze – Skriptfunktion

**Parameter und Ablauf:**

- Bei einer unveränderlichen Liste liegt die Anzahl nach dem letzten Index, also fehlt=0. Der letzte gültige Index ist count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Offenes Fenster nach bekannter ID-Skriptklasse finden

**Parameter und Ablauf:**

- 0x999 ist ein Beispiel für ID; Ersetzen Sie es durch das echte ID des gewünschten Fensters. Index, ID und serial Besitzer sind unterschiedliche Werte.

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```

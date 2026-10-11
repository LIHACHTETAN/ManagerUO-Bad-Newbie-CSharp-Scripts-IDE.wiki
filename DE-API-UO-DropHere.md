[Українська](API-UO-DropHere) · [Русский](RU-API-UO-DropHere) · [English](EN-API-UO-DropHere) · [Deutsch](DE-API-UO-DropHere) · [Français](FR-API-UO-DropHere) · [Italiano](IT-API-UO-DropHere) · [Español](ES-API-UO-DropHere) · [繁體中文](ZH-TW-API-UO-DropHere) · [日本語](JA-API-UO-DropHere) · [한국어](KO-API-UO-DropHere)

# UO.DropHere

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.DropHere(object? arg0);
```

Überträgt den gesamten angegebenen Gegenstand/Stapel am aktuellen Punkt des Charakters auf den Boden.

## Parameter

- `object` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.

## Rückgabewert

int 1 – die Übertragungsanfrage wurde vom Kunden angenommen; 0 – nicht abgeschlossen. Dies ist keine serial oder Serverbestätigung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Es wurde ein Formular mit genau einem Argument registriert. Für einen Teil des Stapels verwenden Sie Drop(item,count) oder MoveItem.
- X/Y/Z werden während des Aufrufs vom Zeichen übernommen. Es ist kein vorheriges DragItem erforderlich.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Einen bekannten Gegenstand werfen – direktes Skript

**Parameter und Ablauf:**

- object - serial, durch real ersetzen.
- Der gesamte Stapel wird auf den Charakter übertragen.

```csharp
var ok = UO.DropHere(0x40001234);
```

### 2. Gespeicherten Namen verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Beute wird über AddObject angegeben.
- Exists prüft die Verfügbarkeit, nicht die Migrationsberechtigung des Servers.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Behandeln von Clientfehlern – Skriptklasse

**Parameter und Ablauf:**

- ok — int 1/0.
- Um das Serverergebnis zu bestätigen, überprüfen Sie separat die Position und den Container des Artikels.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

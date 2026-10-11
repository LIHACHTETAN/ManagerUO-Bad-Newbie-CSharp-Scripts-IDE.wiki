[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

Zeigt Informationen zum geladenen Gegenstand oder Charakter an: serial, graphic/type, Farbe, Koordinaten und Eigenschaften des Objekts.

## Parameter

- `object` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists. In der Form ohne Argumente verwendet das normale Verfahren lasttarget; Der interaktive Befehl fordert Sie auf, ein Objekt mit der Maus auszuwählen.

## Rückgabewert

void – kein Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type, Menge oder true/false zugeordnet werden. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

## Verhalten

- Der Objekttyp bestimmt zusätzliche Felder: Das Element hat Container, Ebene, Menge; Der Charakter hat HP/Mana/Stamina, Bekanntheit und andere Zustände. Ein unzugängliches Objekt gibt eine Nachricht aus, keine Informationen über ein anderes Objekt.
- Info bezieht sich auf Objekte; InfoGump/InfoGumps – zu Serverfenstern, InfoTile – zu Erde/statisch.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Angaben zu Ihrer Person aus dem Drehbuch – Direktskript

**Parameter und Ablauf:**

- object=self – eigener Charakter.
- Der Text wird im Journal ausgegeben. Info hat keine Rückgabezeichenfolge.

```csharp
UO.Info("self");
```

### 2. Überprüfen Sie „Benanntes Objekt – Skriptfunktion“.

**Parameter und Ablauf:**

- Brust muss über AddObject angegeben werden; Dies ist serial der Brust.
- Exists verhindert die Abfrage von Informationen zu einem fehlenden Objekt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Letztes Ziel und separate Lesung type – Szenarioklasse

**Parameter und Ablauf:**

- Info() wählt in diesem Verfahren lasttarget aus.
- GetGraphic gibt separat die numerischen Werte graphic/type zurück. Info selbst gibt nichts zurück.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

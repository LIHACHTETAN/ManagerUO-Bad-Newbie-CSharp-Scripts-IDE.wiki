[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Zeigt Informationen zum Land/statischen Objekt der aktuellen Karte an.

## Parameter

- `x` – Weltkoordinate X. In der Ein-Argument-Form wird Y aus dem Zeichen übernommen.
- `y` – Weltkoordinate Y. Zwei Argumente geben X/Y an; Dieser Befehl hat keine Z- oder Map-Parameter.

## Rückgabewert

void – kein Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type, Menge oder true/false zugeordnet werden. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

## Verhalten

- Ein interaktiver Befehl ohne Argumente öffnet den Bereich für Ground/Static; Die Wahl des Gegenstands oder Charakters wird abgelehnt. Die ausgewählte Kachel wird im Fenster und Journal angezeigt.
- Ein normales Skript ohne Argumente liest die X/Y-Werte des Zeichens ohne Gültigkeitsbereich. Koordinatenformen suchen speziell nach dem Land der angegebenen Zelle: Sie wählen keine statische Z-Ebene aus.
- Im Befehlsmodus wird auch das gefundene Land im Fenster angezeigt. In einem normalen Skript werden Informationen im Protokoll ausgegeben. Um statische Datensätze in einem Array zu lesen, verwenden Sie GetStaticTileData/GetWorldCell.
- Die Karte muss geladen sein. Wenn kein Land vorhanden ist, gibt es kein zurückgegebenes Objekt – eine Meldung wird angezeigt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Der Boden unter der Figur – direktes Drehbuch

**Parameter und Ablauf:**

- Es gibt keine Argumente; In der Prozedur wird X/Y vom Zeichen übernommen.
- Dies ist eine Informationsausgabe, keine Array- oder Layer-Nummer.

```csharp
UO.InfoTile();
```

### 2. Eine bestimmte Zelle ist eine Skriptfunktion

**Parameter und Ablauf:**

- x=1445, y=1690 – Zelle der aktuellen Karte.
- Der Befehl beschreibt den Boden dieser Zelle; Für ein statisches Objekt benötigen Sie eine interaktive Auswahl oder API read static.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

### 3. Benachbarte Zelle entlang X – Szenarioklasse

**Parameter und Ablauf:**

- Es wird nur x übertragen; Y bleibt die Koordinate des Zeichens.
- Höhe und Karte werden nicht als Argumente angegeben.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```

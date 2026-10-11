[Українська](UO-Topic-boats) · [Русский](RU-UO-Topic-boats) · [English](EN-UO-Topic-boats) · [Deutsch](DE-UO-Topic-boats) · [Français](FR-UO-Topic-boats) · [Italiano](IT-UO-Topic-boats) · [Español](ES-UO-Topic-boats) · [繁體中文](ZH-TW-UO-Topic-boats) · [日本語](JA-UO-Topic-boats) · [한국어](KO-UO-Topic-boats)

# Boote

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Kontrolle der Bewegung und des Anhaltens des Bootes; Die Teamverfügbarkeit wird durch das aktuelle Boot und den Server bestimmt.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| MoveBoat | [UO.MoveBoat](DE-UO-Topic-boats#uo-moveboat) |
| StopBoat | [UO.StopBoat](DE-UO-Topic-boats#uo-stopboat) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Bootskontrolle

[UO.MoveBoat](DE-UO-Topic-boats#uo-moveboat) · [UO.StopBoat](DE-UO-Topic-boats#uo-stopboat)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.MoveBoat

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-boats#uo-moveboat)

```csharp
UO.MoveBoat(0, 1);
```

### UO.StopBoat

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-boats#uo-stopboat)

```csharp
UO.StopBoat();
```

## Vollständige Befehlsreferenz

---

<a name="uo-moveboat"></a>
## UO.MoveBoat

[Українська](UO-Topic-boats#uo-moveboat) · [Русский](RU-UO-Topic-boats#uo-moveboat) · [English](EN-UO-Topic-boats#uo-moveboat) · [Deutsch](DE-UO-Topic-boats#uo-moveboat) · [Français](FR-UO-Topic-boats#uo-moveboat) · [Italiano](IT-UO-Topic-boats#uo-moveboat) · [Español](ES-UO-Topic-boats#uo-moveboat) · [繁體中文](ZH-TW-UO-Topic-boats#uo-moveboat) · [日本語](JA-UO-Topic-boats#uo-moveboat) · [한국어](KO-UO-Topic-boats#uo-moveboat)

<a name="uo-moveboat-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

Fordert die Richtung und Geschwindigkeit des Bootes an.

<a name="uo-moveboat-parameter"></a>
### Parameter

- `Direction` – int, niedrige 3 Bits geben die Richtung an 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` - int, begrenzt auf 0..255 und reduziert auf byte; 0 – Stoppanforderung. Protokollcode, nicht Geschwindigkeit in Zellen/Sekunde.

<a name="uo-moveboat-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-moveboat-verhalten"></a>
### Verhalten

- Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(Richtung&7), Klemme(Geschwindigkeit,0,255)). Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.
- Bewegt den Charakter nicht durch Pathfinder, wartet nicht auf einen Schritt und gibt keine Bootskoordinaten zurück. Der Server kann die Anfrage ablehnen.

<a name="uo-moveboat-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-moveboat-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Richtung und Geschwindigkeit des Bootes an.

```csharp
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(Richtung&7), Klemme(Geschwindigkeit,0,255)). Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="uo-moveboat-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bewegt den Charakter nicht durch Pathfinder, wartet nicht auf einen Schritt und gibt keine Bootskoordinaten zurück. Der Server kann die Anfrage ablehnen.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

---

<a name="uo-stopboat"></a>
## UO.StopBoat

[Українська](UO-Topic-boats#uo-stopboat) · [Русский](RU-UO-Topic-boats#uo-stopboat) · [English](EN-UO-Topic-boats#uo-stopboat) · [Deutsch](DE-UO-Topic-boats#uo-stopboat) · [Français](FR-UO-Topic-boats#uo-stopboat) · [Italiano](IT-UO-Topic-boats#uo-stopboat) · [Español](ES-UO-Topic-boats#uo-stopboat) · [繁體中文](ZH-TW-UO-Topic-boats#uo-stopboat) · [日本語](JA-UO-Topic-boats#uo-stopboat) · [한국어](KO-UO-Topic-boats#uo-stopboat)

<a name="uo-stopboat-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.StopBoat();
```

Fordert das Boot auf, die Bewegung einzustellen.

<a name="uo-stopboat-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-stopboat-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-stopboat-verhalten"></a>
### Verhalten

- StopBoat ruft BoatMovingManager.MoveRequest mit Player.Direction (oder North ohne Player) und speed=0 auf. Die Anfrage gibt nicht die Serverposition des Bootes zurück.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="uo-stopboat-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-stopboat-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="uo-stopboat-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert das Boot auf, die Bewegung einzustellen.

```csharp
UO.StopBoat();
```

<a name="uo-stopboat-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- StopBoat ruft BoatMovingManager.MoveRequest mit Player.Direction (oder North ohne Player) und speed=0 auf. Die Anfrage gibt nicht die Serverposition des Bootes zurück.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stopboat-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```

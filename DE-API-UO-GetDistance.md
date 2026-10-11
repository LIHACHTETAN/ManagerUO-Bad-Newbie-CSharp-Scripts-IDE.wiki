[Українська](API-UO-GetDistance) · [Русский](RU-API-UO-GetDistance) · [English](EN-API-UO-GetDistance) · [Deutsch](DE-API-UO-GetDistance) · [Français](FR-API-UO-GetDistance) · [Italiano](IT-API-UO-GetDistance) · [Español](ES-API-UO-GetDistance) · [繁體中文](ZH-TW-API-UO-GetDistance) · [日本語](JA-API-UO-GetDistance) · [한국어](KO-API-UO-GetDistance)

# UO.GetDistance

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

Misst den Abstand in Zellen basierend auf den maximalen X/Y-Unterschieden. Dies ist eine geometrische Schätzung ohne Wegfindung.

## Parameter

- `id` – Ein Argument: serial oder der Alias ​​des geladenen Objekts, die Entfernung, die Sie erreichen möchten.
- `ObjID` – Ein Argument: serial oder der Alias ​​des geladenen Objekts, die Entfernung, die Sie erreichen möchten.
- `x` – Zwei Argumente: Weltziel. Der Anfang ist GetX(self), GetY(self).
- `y` – Zwei Argumente: Weltziel. Der Anfang ist GetX(self), GetY(self).
- `id1` – In Form mit drei Argumenten – serial/Alias ​​des Objekts, dessen Koordinaten als Ursprung dienen.
- `x1` – In Form von vier Argumenten die Koordinaten des Ursprungs. Für dieses Formular wird kein Objekt benötigt.
- `y1` – In Form von vier Argumenten die Koordinaten des Ursprungs. Für dieses Formular wird kein Objekt benötigt.
- `x2` – In Formularen mit drei/vier Argumenten die Endkoordinaten. Verwechseln Sie sie nicht mit serial des zweiten Objekts.
- `y2` – In Formularen mit drei/vier Argumenten die Endkoordinaten. Verwechseln Sie sie nicht mit serial des zweiten Objekts.

## Rückgabewert

int - max(abs(x2-x1), abs(y2-y1)): Horizontal, vertikal und diagonal zu einer benachbarten Zelle haben einen Abstand 1. Höhe Z und Hindernisse werden nicht berücksichtigt. Für das unbekannte serial gibt die Ein-Argument-Form 0 zurück; für ein vorhandenes Objekt ohne Zeichen - 65535. Für die unbekannte ID1 verwendet das Formular mit drei Argumenten (0,0). Überprüfen Sie daher zuerst Exists(id1).

## Verhalten

- Die Einzelobjektform verwendet das aktuelle World.RangeSize-Bereichszentrum und die letzte Position in der Schrittwarteschlange des sich bewegenden Mobs. Während der Bewegung kann das Ergebnis von der Berechnung über GetX/GetY abweichen.
- Koordinatenformulare funktionieren mit übergebenen Zahlen. Verwenden Sie für Spielkoordinaten den Bereich 0..65535; Extremwerte von int und Differenzüberlauf sind keine unterstützten Koordinaten.
- Das Team verspricht nicht, dass das Ziel erreichbar sein wird. Zum Bewegen benötigen Sie MoveXY/NewMoveXY und die Überprüfung des Ergebnisses; Wände können den eigentlichen Weg verlängern.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Bereich zum Ziel prüfen – direktes Skript

**Parameter und Ablauf:**

- Ziel ist serial, nicht type. Die Exists-Prüfung verhindert, dass der Nullpunkt eines unbekannten Objekts mit einem nahen Ziel verwechselt wird.
- distance<=2 prüft den X/Y-Abstand. Sichtbarkeit und Passierbarkeit werden separat geprüft.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Abstand zwischen zwei Punkten – Skriptfunktion

**Parameter und Ablauf:**

- x1=100, y1=200, x2=103, y2=204. Die Unterschiede sind 3 und 4.
- Das Ergebnis ist 4, nicht 7 und nicht das euklidische 5.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

### 3. Beginnen Sie mit einem Objekt und Ihrer Charakter-Skriptklasse

**Parameter und Ablauf:**

- Die beiden x/y-Argumente verwenden die aktuelle Position von self. Mit den drei Argumenten id1/x2/y2 können Sie das Startobjekt explizit angeben.
- Bei konstanter Position sind beide Größen gleich 3. Die Koordinaten müssen innerhalb der Grenzen der Karte bleiben.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```

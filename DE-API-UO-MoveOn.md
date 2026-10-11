[Українська](API-UO-MoveOn) · [Русский](RU-API-UO-MoveOn) · [English](EN-API-UO-MoveOn) · [Deutsch](DE-API-UO-MoveOn) · [Français](FR-API-UO-MoveOn) · [Italiano](IT-API-UO-MoveOn) · [Español](ES-API-UO-MoveOn) · [繁體中文](ZH-TW-API-UO-MoveOn) · [日本語](JA-API-UO-MoveOn) · [한국어](KO-API-UO-MoveOn)

# UO.MoveOn

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.MoveOn();
```

Ermöglicht kompatible PMove-Schlüsselschritte.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

## Verhalten

- Ändert das Flag MoveEnabled im Laufzeitzustand. Dies ist keine universelle Zeichensperre: NewMoveXY, MoveXYZ, Step und die Maus werden nicht von diesem Flag gesteuert.
- MoveOff stoppt einen bereits laufenden Pathfinder nicht; es erfordert MoverStop.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Schlüsselschrittauflösung ändern – Direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- Das PMove-Flag wird ohne Rückgabewert geändert.

```csharp
UO.MoveOn();
```

### 2. Nächste PMove-Skriptfunktion explizit zulassen

**Parameter und Ablauf:**

- MoveOn ermöglicht wichtige Schritte vor PMove; MoveOff schaltet sich nach dem normalen Abschluss aus.
- Dies sind sequentielle Befehle; Eine deaktivierte Flagge bedeutet nicht für alle Verfahren einen Notstopp.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

### 3. Schlüsselbewegung vor PMove wiederherstellen – Skriptklasse

**Parameter und Ablauf:**

- MoveOn aktiviert kompatible PMove-Schlüsselschritte und gibt keinen Wert zurück. Das Ergebnis der Bewegung wird anhand der Koordinaten überprüft; MoveOn steuert nicht alle Bewegungsmodi.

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
        UO.MoveOn();
        int destinationX = UO.GetX() + 1;
        int destinationY = UO.GetY();
        UO.PMove(destinationX, destinationY);
        UO.Print($"Reached requested tile: {UO.GetX() == destinationX && UO.GetY() == destinationY}");
        return null;
    }
}
```

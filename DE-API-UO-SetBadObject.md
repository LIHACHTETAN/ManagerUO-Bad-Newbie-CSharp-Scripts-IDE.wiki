[Українська](API-UO-SetBadObject) · [Русский](RU-API-UO-SetBadObject) · [English](EN-API-UO-SetBadObject) · [Deutsch](DE-API-UO-SetBadObject) · [Français](FR-API-UO-SetBadObject) · [Italiano](IT-API-UO-SetBadObject) · [Español](ES-API-UO-SetBadObject) · [繁體中文](ZH-TW-API-UO-SetBadObject) · [日本語](JA-API-UO-SetBadObject) · [한국어](KO-API-UO-SetBadObject)

# UO.SetBadObject

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

Schließt die folgenden Routen aus und fragt die Pfade von Zellen um geladene Weltobjekte ab, die von graphic und hue ausgewählt wurden.

## Parameter

- `ObjType` – Grafik/type des Artikels, 0..65535. 0xFFFF oder -1 erlaubt jeden Typ. Dies ist keine serial-spezifische Instanz.
- `Color` – Farbton des Artikels, 0..65535. 0xFFFF oder -1 erlaubt jede Farbe; 0 bedeutet genau hue 0.
- `Radius` – Radius in Zellen, 0..255 einschließlich. 0 schließt eine Elementzelle aus. R schließt das Quadrat max(abs(dx),abs(dy)) <= R um es herum aus, einschließlich der diagonalen Zellen.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

## Verhalten

- Parameter sind erforderlich. Ein ungeeigneter Bereich führt eher zu einem Skriptfehler als zu einer stillen Abschneidung der Zahl.
- Die Regeln werden in der aktuellen Laufzeit akkumuliert. Matching-Regeln werden kombiniert: Der größte Radius wird auf ein Element angewendet. ClearBadObjectList entfernt alle diese Regeln.
- Geladene dynamische Elemente mit Container=0 werden berücksichtigt, einschließlich für den Kunden zugänglicher Türen. Elemente in Containern, NPC und Kartenstatik werden von diesem Filter nicht ausgewählt. Für Zeichen verwenden Sie avoidMobiles, für einzelne Zellen verwenden Sie SetBadLocation.
- Wenn Sie MoveXY/NewMoveXY/MoveXYZ/PMove oder GetPathArray/GetPathArray3D starten, wird eine Momentaufnahme der Regeln und Positionen der Elemente erstellt. Weitere Änderungen an der Welt und der Liste ändern diesen Schnappschuss nicht; Ein neuer Start erhält neue Daten.
- Der Filter sendet nichts an den Server, zwingt den geschlossenen Container nicht zum Laden von Inhalten und verändert die manuelle Bewegung nicht. Für X/Y-Regeln gibt es keine separate Z-Grenze.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Objekte eines bestimmten Typs umgehen – direktes Skript

**Parameter und Ablauf:**

- ObjType=0x398C – Beispiel graphic: Ersetzen Sie es durch die Art des Hindernisses auf Ihrem Server. Color=0xFFFF wählt eine beliebige Farbe aus; Radius=1 eliminiert ein 3×3-Quadrat um jedes passende Element.
- NewMoveXY geht fünf Zellen nach Osten, mit exaktem X/Y, zu Fuß, ohne Rückruf und mit Timeout=5000 ms. ok=1 bedeutet das Erreichen des Ziels; 0 bestätigt den Bypass nicht.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

### 2. Pfad mit exakter Farbe ohne Bewegung prüfen – Script-Funktion

**Parameter und Ablauf:**

- Color=0x0044 wählt nur hue aus und Radius=0 schließt nur die Zelle aus, die vom Element belegt ist. ClearBadObjectList entfernt die vorherigen Typ- und Farbregeln.
- GetPathArray gibt die Einträge [x,y,z] zurück, einschließlich des Ursprungs. Ein leeres Array bedeutet, dass angesichts der aktuellen Einschränkungen kein vollständiger Pfad vorhanden ist. Der Charakter bleibt an Ort und Stelle.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Zellen aller Objekte in der Welt-Skriptklasse vorübergehend ausschließen

**Parameter und Ablauf:**

- ObjType=-1 und Color=-1 sind beide Platzhalter. Radius=0 schließt die Zellen aller geladenen Weltgegenstände aus, nicht jedoch NPC oder den Inhalt der Taschen.
- Die Bereinigung gilt für zukünftige Anfragen. Der bereits empfangene Pfad wird gespeichert; Dies ist ein Array von Koordinaten, keine aktive Route.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

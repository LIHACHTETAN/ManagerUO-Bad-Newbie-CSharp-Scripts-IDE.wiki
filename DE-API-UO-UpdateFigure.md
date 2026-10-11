[Українська](API-UO-UpdateFigure) · [Русский](RU-API-UO-UpdateFigure) · [English](EN-API-UO-UpdateFigure) · [Deutsch](DE-API-UO-UpdateFigure) · [Français](FR-API-UO-UpdateFigure) · [Italiano](IT-API-UO-UpdateFigure) · [Español](ES-API-UO-UpdateFigure) · [繁體中文](ZH-TW-API-UO-UpdateFigure) · [日本語](JA-API-UO-UpdateFigure) · [한국어](KO-API-UO-UpdateFigure)

# UO.UpdateFigure

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.UpdateFigure(object? arg0, object? arg1);
```

Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.

## Parameter

- `FigureID` - int ID im Zustand. MapFigures wurde von AddFigure empfangen. Unbekannt ID ergibt 0.
- `figure` – Array oder String mit |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Mindestens erste 9 numerische Felder; worldNum ist standardmäßig die aktuelle Karte, der Text ist standardmäßig leer.
- `figure[0] (kind)` – Art sollte 0..4 sein, Koordinate – 0..1, FigureID – positiv. WorldMapGump.SetYokoMapFigure gibt 0 zurück, wenn diese Grenzen verletzt werden.
- `figure[1] (coord)` – Art sollte 0..4 sein, Koordinate – 0..1, FigureID – positiv. WorldMapGump.SetYokoMapFigure gibt 0 zurück, wenn diese Grenzen verletzt werden.

## Rückgabewert

Numerisches Flag int: 1 – Parsing war erfolgreich und Bridge. SetMapFigure gab ein Ergebnis ungleich Null zurück, woraufhin der Datensatz aktualisiert wurde; 0 – nein ID, Struktur-/numerischer Textfeldfehler oder Brücke fehlgeschlagen.

## Verhalten

- TryMapFigureArg akzeptiert Array oder |string. Die ersten 9-Felder werden konvertiert; Numerischer Text wird durch TryStr2Int geprüft. Nicht unterstützte Ansicht/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript beschädigen.
- Bei einem Ausfall der Bridge wird der vorhandene Laufzeiteintrag nicht ersetzt. Bei Erfolg werden SerializeMapFigure mit 10 numerischen Feldern und Text gespeichert. Die Figur ist nur lokal, kein Serverelement.
- Art: 0 Linie, 1 Ellipse (32 Kontursegment), 2 Rechteckkontur, 3 Pfeil, 4 Text. coord=0 – Weltkoordinaten mit Konvertierung in die Karte, coord=1 – Pixel relativ zum Kartenzeichnungsbereich. x1/y1 und x2/y2 – Enden/Grenzen; für den Weltpfeil legt x2=y2=0 den Anfang des Spielers und das Ziel von x1/y1 fest. Farbe – 0x00BBGGRR (Moll byte Rot), Umrissfarbe. brushColor/brushStyle werden gespeichert, aber beim Rendern werden sie nicht gelesen: Es gibt keine Füllung. worldNum<0 wird auf jeder Karte angezeigt, ansonsten nur auf der angegebenen. Der Text wird am ersten Punkt (+3 Pixel für Nicht-Text-Formen) in der Kartenschriftart gezeichnet, nicht in der Umrissfarbe.
- WorldMapGump speichert Bilder im statischen Wörterbuch des Prozesses. Reguläre Skripte/Chats/Makros einer Welt/eines Profils verwenden ein gemeinsames GetPersistentState und einen Zähler ID; Einzelne Manager-Prozesse teilen keine Zeichnungen. World.Clear/YokoScripts.Clear und der Ladeprofilstatus löschen oder stellen dieses Wörterbuch nicht wieder her (der Loader stellt nur UserStatics wieder her). Daher können Zeichnungen unter Berücksichtigung von worldNum einen Welt-/Profilwechsel im selben Prozess überstehen; Der neue Zustand kann eine bereits vorhandene ID-Zeichnung erneut hervorheben. ClearFigures löscht explizit Zeichnungen und aktuelle Zustandsdatensätze. Erfolg – ​​Daten werden geschrieben/gelöscht, kein Anzeigenachweis.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- TryMapFigureArg akzeptiert Array oder |string. Die ersten 9-Felder werden konvertiert; Numerischer Text wird durch TryStr2Int geprüft. Nicht unterstützte Ansicht/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript beschädigen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bei einem Ausfall der Bridge wird der vorhandene Laufzeiteintrag nicht ersetzt. Bei Erfolg werden SerializeMapFigure mit 10 numerischen Feldern und Text gespeichert. Die Figur ist nur lokal, kein Serverelement.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

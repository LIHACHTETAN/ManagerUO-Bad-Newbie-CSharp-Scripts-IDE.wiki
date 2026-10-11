[Українська](API-UO-Track) · [Русский](RU-API-UO-Track) · [English](EN-API-UO-Track) · [Deutsch](DE-API-UO-Track) · [Français](FR-API-UO-Track) · [Italiano](IT-API-UO-Track) · [Español](ES-API-UO-Track) · [繁體中文](ZH-TW-API-UO-Track) · [日本語](JA-API-UO-Track) · [한국어](KO-API-UO-Track)

# UO.Track

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Track();
void UO.Track(object? arg0);
void UO.Track(object? arg0, object? arg1, object? arg2);
```

Erstellt oder entfernt einen lokalen Pfeil zu Koordinaten. Hilft, den Ort der Rückkehr zu markieren. Löst nicht die Fähigkeit „Tracking“ aus, sucht nicht nach Kreaturen und bewegt den Charakter nicht.

## Parameter

- `flag` – 0 – lokalen Pfeil entfernen; jedes andere Ganze - zeigen. UO.Track() und UO.Track(1) platzieren es im aktuellen X/Y des Charakters. UO.Track(1, x, y) platziert es an der angegebenen Stelle; UO.Track(0, x, y) ignoriert Koordinaten. Die Zwei-Parameter-Form ist nicht im registrierten API enthalten.
- `flagRaw` – 0 – lokalen Pfeil entfernen; jedes andere Ganze - zeigen. UO.Track() und UO.Track(1) platzieren es im aktuellen X/Y des Charakters. UO.Track(1, x, y) platziert es an der angegebenen Stelle; UO.Track(0, x, y) ignoriert Koordinaten. Die Zwei-Parameter-Form ist nicht im registrierten API enthalten.
- `x` – Zellenkoordinaten auf der aktuellen Karte, keine Fensterpixel. Z und Kartennummer werden nicht akzeptiert. Wählen Sie einen vorhandenen Punkt auf Ihrer Karte aus. Das Team prüft nicht das Gelände, plant keine Route und verfolgt kein sich bewegendes Ziel.
- `y` – Zellenkoordinaten auf der aktuellen Karte, keine Fensterpixel. Z und Kartennummer werden nicht akzeptiert. Wählen Sie einen vorhandenen Punkt auf Ihrer Karte aus. Das Team prüft nicht das Gelände, plant keine Route und verfolgt kein sich bewegendes Ziel.

## Rückgabewert

void – kein Wert; Der Befehl gibt keinen Bewegungserfolg oder bool zurück. Es wird nur der lokale Token geändert.

## Verhalten

- Server- und lokale Pfeile werden getrennt gespeichert. Track(0) entfernt den Serverpfeil nicht. Ohne Grafik wird der Marker gespeichert und erscheint beim Öffnen des Fensters. Durch das Schließen des Spielfensters werden keine Markierungen entfernt; Durch das Unterbrechen der Verbindung werden sie gelöscht. Der Server kann seinen Pfeil bewegen oder entfernen. Koordinaten beweisen nicht, dass das Ziel erreichbar ist.
- Zellenkoordinaten auf der aktuellen Karte, keine Fensterpixel. Z und Kartennummer werden nicht akzeptiert. Wählen Sie einen vorhandenen Punkt auf Ihrer Karte aus. Das Team prüft nicht das Gelände, plant keine Route und verfolgt kein sich bewegendes Ziel.
- 0 – lokalen Pfeil entfernen; jedes andere Ganze - zeigen. UO.Track() und UO.Track(1) platzieren es im aktuellen X/Y des Charakters. UO.Track(1, x, y) platziert es an der angegebenen Stelle; UO.Track(0, x, y) ignoriert Koordinaten. Die Zwei-Parameter-Form ist nicht im registrierten API enthalten.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- UO.Track() merkt sich den aktuellen Punkt: Nach dem Verlassen zeigt der Pfeil zurück. Der Punkt wird nicht automatisch nach dem Zeichen aktualisiert.

```csharp
UO.Track();
```

### 2. Spielzustand – Szenariofunktion

**Parameter und Ablauf:**

- Zeigt einen lokalen Pfeil zu 1450,1690 auf der aktuellen Karte an. Wenn Sie sich bereits innerhalb eines Quadrats befinden, entfernt Track(0) es. Ersetzen Sie Ihre Koordinaten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Funktion MarkIfDistant verwendet das gleiche X/Y und den gleichen Abstand: Wenn das Ziel weiter als zwei Zellen entfernt ist, platziert sie einen Pfeil, andernfalls entfernt sie ihn. Die gesamte Funktion ist unten dargestellt; Hier gibt es keine Bewegung oder Erwartung, etwas zu erreichen.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

[Українська](API-UO-GetPathArray3D) · [Русский](RU-API-UO-GetPathArray3D) · [English](EN-API-UO-GetPathArray3D) · [Deutsch](DE-API-UO-GetPathArray3D) · [Français](FR-API-UO-GetPathArray3D) · [Italiano](IT-API-UO-GetPathArray3D) · [Español](ES-API-UO-GetPathArray3D) · [繁體中文](ZH-TW-API-UO-GetPathArray3D) · [日本語](JA-API-UO-GetPathArray3D) · [한국어](KO-API-UO-GetPathArray3D)

# UO.GetPathArray3D

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Berechnet ein Array des vollständigen Pfads zwischen zwei Punkten auf der Welt mit Höhenkontrolle und zusätzlichen Filtern.

## Parameter

- `startX` – Anfangswelt X, 0..65535.
- `startY` – Anfangswelt Y, 0..65535.
- `startZ` – Anfangshöhe -128..127.
- `finishX` – Zielwelt X, 0..65535.
- `finishY` – Zielwelt Y, 0..65535.
- `finishZ` – Zielhöhe -128..127.
- `map` – Nummer der aktuell geladenen Karte, zum Beispiel UO.WorldNum(). Die andere Karte ergibt ein leeres Array einschließlich passender X/Y/Z.
- `accuracyXY` – Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.
- `accuracyZ` – Höhentoleranz: abs (tatsächliches Z – erforderliches Z), begrenzt durch 0..255. Null erfordert eine genaue Höhe; 255 deaktiviert praktisch die Z-Grenze.
- `run` – Erforderliches kompatibles Laufflag. Die Anfrage bewegt nichts; In dieser Form ist „Optimiert“ immer true, sodass sich bei „Ausführen“ weder die Reihenfolge der Zellen noch die Anzahl der Schritte ändert.
- `maxSteps` – Optionale Begrenzung der Anzahl der Pfadkanten ohne Startpunkt. 0/negativ/abwesend verwenden Sie den allgemeinen Grenzwert 4096. Im Gegensatz zu den beobachteten Veränderungen in NewMoveXY werden hier Zellen berücksichtigt.
- `maxDistance` – Optionale Begrenzung der anfänglichen Entfernung max(abs(dx),abs(dy)) zum Ziel. 0/Abwesenheit deaktiviert es. Dies ist nicht die erlaubte Abweichung während der Durchquerung und nicht die Länge des gefundenen Pfades.
- `avoidMobiles` – true schließt X/Y geladene Zeichen aus, außer self, durch Snapshot zu Beginn des Anrufs; Die Höhe dieses Filters wird nicht berücksichtigt. Der Standardwert ist false. Die normale Kundenfreigabeprüfung gilt weiterhin.
- `avoidStatics` - true schließt eine Zelle mit statischem Eintrag aus, auch wenn dieser befahrbar ist oder sich auf einer anderen Höhe befindet. Der Standardwert ist false. Dabei handelt es sich um einen strengen Filter und nicht nur um ein Verbot unpassierbarer Mauern.
- `allowDoors` – true ermöglicht einen vorläufigen Pfad durch eine gefundene Türkachel, auch wenn die geschlossene Tür die normale Prüfung nicht besteht. Der Standardwert ist false. Die Tür öffnet sich nicht; Zugang, Z und Durchlässigkeit müssen bei der Ausführung erneut überprüft werden.
- `allowDiagonal` - true/absent ermöglicht acht Richtungen mit Winkelprüfung; false – nur vier Vorwärtsrichtungen.

## Rückgabewert

Array von `[x,y,z]`-Datensätzen, jedes Feld ist ein int. `[0]` des äußeren Arrays ist der Startpunkt; der letzte Eintrag liegt innerhalb der vorgegebenen Solltoleranz. Die Anzahl der Schritte beträgt ArrayLength(Pfad)-1 nur für ein nicht leeres Array. Ein leeres Array `[]` bedeutet, dass der vollständige gültige Pfad nicht erhalten wurde (Ziel/Karte nicht erreichbar, Einschränkungen oder Suchbeschränkung). Wenn der Startpunkt bereits geeignet ist, wird ein Datensatz zurückgegeben und die Anzahl der Schritte beträgt 0. Der Teilpfad wird nicht zurückgegeben.

## Verhalten

- Das Team berechnet nur die Route; Es startet keine Bewegung und öffnet keine Türen. Verwenden Sie zum Ausführen NewMoveXY/MoveXYZ und überprüfen Sie das eigene Ergebnis.
- Die Suche vermeidet Hindernisse, indem benachbarte Züge als gleich teuer angesehen werden. Auf einer konstanten Karte wird der Weg mit der geringsten Anzahl von Schritten gesucht. Die tatsächliche Durchgängigkeit jeder Rippe wird überprüft, einschließlich der Höhe und Einschränkungen der Diagonalen des Kunden.
- Nicht mehr als 4096 Knoten geöffnet und nicht mehr als 4096 Schritte. Das Arbeitslimit kann zu einem leeren Array führen, selbst wenn ein langer, komplexer Pfad vorhanden ist. Teilen Sie lange Strecken in Abschnitte ein.
- Im Client wird die Berechnung in Abschnitte von bis zu 32 Knoten aufgeteilt, mit einer Budgetprüfung von etwa 1 ms zwischen den Knoten. Die Stornierung wird zwischen den Portionen überprüft. Das Lesen der Karte bleibt im Spielthread; Es ist kein Versprechen einer festen Lesezeit für einzelne Festplatten.
- Die Karte kann sich nach der Überprüfung ändern: Charaktere bewegen sich, Türen schließen sich, der Server korrigiert die Situation. Das resultierende Array ist ein Plan für verfügbare lokale Daten, keine Serverbestätigung.
- SetBadLocation schließt Zellen aus, SetBadObject schließt Bereiche um geeignete geladene Weltobjekte aus. Es wird ein Snapshot Ihrer Laufzeitlisten zum Zeitpunkt der Anfrage verwendet; Verbote von einem anderen Start werden nicht vererbt. Die Startzelle wird nicht auf Status überprüft: Sie wird durch den aufrufenden Code angegeben. Sie können kein beliebiges Z innerhalb einer Wand als gültige Startposition verwenden.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Pfad auf gleicher Höhe mit präziser Toleranz – Direktschrift

**Parameter und Ablauf:**

- Die ersten drei Werte sind die ursprünglichen X/Y/Z-Werte; Die nächsten drei sind der Zweck.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 erfordern eine genaue Position. run=false löst kein Gehen aus.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Alle Parameter mit Filtern sind eine Skriptfunktion

**Parameter und Ablauf:**

- Ziel 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true bleibt ein Kompatibilitätsflag.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. Das Array ist möglicherweise leer.
- Der Türabstand ist eine Planungsannahme; Es gibt keine Garantie für Öffnung und Durchgang.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Lesen Sie den letzten erreichten Punkt – Skriptklasse

**Parameter und Ablauf:**

- accuracyXY=2/accuracyZ=5 löst den nächstgelegenen geeigneten Punkt auf; maxSteps=100.
- last ist der letzte Eintrag im Plan, nicht die aktuelle Position des Charakters. Das Team bewegt ihn nicht.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

# UO.GetPathArray3D

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Berechnet ein Array des vollständigen Pfads zwischen zwei Punkten auf der Welt mit Höhenkontrolle und zusätzlichen Filtern.

## Genaue Syntax

```text
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any, allowDiagonal:Any) -> Array
```

## Parameter

- `startX` — Ursprüngliche Welt X, 0..65535.
- `startY` — Ursprüngliche Welt Y, 0..65535.
- `startZ` — Anfangshöhe -128..127.
- `finishX` — Zielwelt X, 0..65535.
- `finishY` — Zielwelt Y, 0..65535.
- `finishZ` — Zielhöhe -128..127.
- `map` — Nummer der aktuell geladenen Karte, zum Beispiel UO.WorldNum(). Die andere Karte ergibt ein leeres Array einschließlich der passenden X/Y/Z.
- `accuracyXY` — Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert genau X/Y.
- `accuracyZ` — Höhentoleranz: abs (tatsächliches Z – erforderliches Z), begrenzt durch 0..255. Null erfordert eine genaue Höhe; 255 deaktiviert praktisch die Einschränkung von Z.
- `run` — Obligatorische kompatible Laufflagge. Die Anfrage bewegt nichts; In dieser Form ist Optimized immer TRUE, sodass run weder die Reihenfolge der Zellen noch die Anzahl der Schritte ändert.
- `maxSteps` — Eine optionale Begrenzung der Anzahl der Pfadkanten ohne Startpunkt. 0/negativ/abwesend verwenden Sie den allgemeinen Grenzwert 4096. Im Gegensatz zu den beobachteten Veränderungen in NewMoveXY werden hier Zellen gezählt.
- `maxDistance` — Eine optionale Begrenzung der anfänglichen Entfernung max(abs(dx),abs(dy)) zum Ziel. 0/absence deaktiviert es. Dies ist nicht die erlaubte Abweichung während der Durchquerung und nicht die Länge des gefundenen Pfades.
- `avoidMobiles` — TRUE schließt geladene Zeichen X/Y aus, außer self, durch Snapshot zu Beginn des Aufrufs; Die Höhe dieses Filters wird nicht berücksichtigt. Standard FALSE. Die normale Kundenfreigabeprüfung gilt weiterhin.
- `avoidStatics` — TRUE schließt eine Zelle mit einem beliebigen static-Eintrag aus, auch wenn diese passierbar ist oder sich auf einer anderen Höhe befindet. Standard FALSE. Dabei handelt es sich um einen strengen Filter und nicht nur um ein Verbot unpassierbarer Mauern.
- `allowDoors` — TRUE ermöglicht einen vorläufigen Pfad durch eine gefundene Türkachel, selbst wenn eine geschlossene Tür eine normale Prüfung nicht besteht. Der Standardwert ist FALSE. Die Tür öffnet sich nicht; Zugriff, Z und Durchgängigkeit während der Ausführung müssen erneut überprüft werden.
- `allowDiagonal` — TRUE/absence ermöglicht acht Richtungen mit Winkelprüfung; FALSE – nur vier Vorwärtsrichtungen.

## Rückgabewert

Array aus `[x,y,z]`-Datensätzen, jedes Feld ist Integer. `[0]` des äußeren Arrays ist der Ausgangspunkt; der letzte Eintrag liegt innerhalb der vorgegebenen Solltoleranz. Die Anzahl der Schritte ist nur für ein nicht leeres Array gleich GetArrayLength(path)-1. Ein leeres `[]`-Array bedeutet, dass der vollständige gültige Pfad nicht abgerufen wurde (Ziel/Karte nicht erreichbar, Einschränkungen oder Suchbeschränkung). Wenn der Startpunkt bereits geeignet ist, wird ein Datensatz zurückgegeben und die Anzahl der Schritte beträgt 0. Der Teilpfad wird nicht zurückgegeben.

## Verhalten

- Das Team berechnet nur die Route; Es startet keine Bewegung und öffnet keine Türen. Verwenden Sie zur Ausführung NewMoveXY/MoveXYZ und überprüfen Sie deren eigenes Ergebnis.
- Die Suche vermeidet Hindernisse, indem benachbarte Züge als gleich teuer angesehen werden. Auf einer konstanten Karte wird der Weg mit der geringsten Anzahl von Schritten gesucht. Die tatsächliche Durchgängigkeit jeder Rippe wird überprüft, einschließlich der Höhe und Einschränkungen der Diagonalen des Kunden.
- Nicht mehr als 4096 geöffnete Knoten und nicht mehr als 4096 Schritte. Das Arbeitslimit kann zu einem leeren Array führen, selbst wenn ein langer, komplexer Pfad vorhanden ist. Teilen Sie lange Strecken in Abschnitte ein.
- Im Client wird die Berechnung in Abschnitte von bis zu 32 Knoten aufgeteilt, mit einer Budgetprüfung von etwa 1 ms zwischen den Knoten. Die Stornierung wird zwischen den Portionen überprüft. Das Lesen der Karte bleibt im Spielthread; Es ist kein Versprechen einer festen Lesezeit für einzelne Festplatten.
- Die Karte kann sich nach der Überprüfung ändern: Charaktere bewegen sich, Türen schließen sich, der Server korrigiert die Situation. Das resultierende Array ist ein Plan für verfügbare lokale Daten, keine Serverbestätigung.
- SetBadLocation schließt Zellen aus, SetBadObject schließt Bereiche um geeignete geladene Weltobjekte aus. Es wird ein Snapshot Ihrer runtime-Listen zum Zeitpunkt der Anfrage verwendet; Verbote von einem anderen Start werden nicht vererbt. Die Startzelle wird nicht auf Status überprüft: Sie wird durch den aufrufenden Code angegeben. Sie können kein beliebiges Z innerhalb einer Wand als gültige Startposition verwenden.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Register

Berechnet ein Array des vollständigen Pfads zwischen zwei Punkten auf der Welt mit Höhenkontrolle und zusätzlichen Filtern. Das Team berechnet nur die Route; Es startet keine Bewegung und öffnet keine Türen. Verwenden Sie zur Ausführung NewMoveXY/MoveXYZ und überprüfen Sie deren eigenes Ergebnis. Die Suche vermeidet Hindernisse, indem benachbarte Züge als gleich teuer angesehen werden. Auf einer konstanten Karte wird der Weg mit der geringsten Anzahl von Schritten gesucht. Die tatsächliche Durchgängigkeit jeder Rippe wird überprüft, einschließlich der Höhe und Einschränkungen der Diagonalen des Kunden. Nicht mehr als 4096 geöffnete Knoten und nicht mehr als 4096 Schritte. Das Arbeitslimit kann zu einem leeren Array führen, selbst wenn ein langer, komplexer Pfad vorhanden ist. Teilen Sie lange Strecken in Abschnitte ein. Im Client wird die Berechnung in Abschnitte von bis zu 32-Knoten aufgeteilt, mit einer Budgetprüfung von etwa 1 ms zwischen den Knoten. Die Stornierung wird zwischen den Portionen überprüft. Das Lesen der Karte bleibt im Spielthread; Es ist kein Versprechen einer festen Lesezeit für einzelne Festplatten. Die Karte kann sich nach der Überprüfung ändern: Charaktere bewegen sich, Türen schließen sich, der Server korrigiert die Situation. Das resultierende Array ist ein Plan für verfügbare lokale Daten, keine Serverbestätigung. SetBadLocation schließt Zellen aus, SetBadObject schließt Bereiche um geeignete geladene Weltobjekte aus. Es wird ein Snapshot Ihrer runtime-Listen zum Zeitpunkt der Anfrage verwendet; Verbote von einem anderen Start werden nicht vererbt. Die Startzelle wird nicht auf Status überprüft: Sie wird durch den aufrufenden Code angegeben. Sie können keinen beliebigen Z innerhalb einer Wand als gültige Startposition verwenden.

```csharp
                string[] names = { "startX", "startY", "startZ", "finishX", "finishY", "finishZ", "map", "accuracyXY", "accuracyZ", "run", "maxSteps", "maxDistance", "avoidMobiles", "avoidStatics", "allowDoors", "allowDiagonal" };
                metadata.Add(new NativeSubrutineDefinition("UO.GetPathArray3D", capturedArity,
                    values => CompactGetPathArray3D(values),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactGetPathArray3D", names, capturedArity,
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

Das Ergebnis des externen Befehls ist Array aus den Datensätzen `[x,y,z]`, jedes Feld ist Integer. `[0]` des äußeren Arrays ist der Ausgangspunkt; der letzte Eintrag liegt innerhalb der vorgegebenen Solltoleranz. Die Anzahl der Schritte ist nur für ein nicht leeres Array gleich GetArrayLength(path)-1. Ein leeres `[]`-Array bedeutet, dass der vollständige gültige Pfad nicht abgerufen wurde (Ziel/Karte nicht erreichbar, Einschränkungen oder Suchbeschränkung). Wenn der Startpunkt bereits geeignet ist, wird ein Datensatz zurückgegeben und die Anzahl der Schritte beträgt 0. Der Teilpfad wird nicht zurückgegeben.


## Beispiele

### Weg auf gleicher Höhe mit präziser Toleranz

```vb
# Weg auf gleicher Höhe mit präziser Toleranz
#
# Berechnet ein Array des vollständigen Pfads zwischen zwei Punkten auf der Welt mit
# Höhenkontrolle und zusätzlichen Filtern.
#
# Array aus `[x,y,z]`-Datensätzen, jedes Feld ist Integer. `[0]` des äußeren Arrays ist der
# Ausgangspunkt; der letzte Eintrag liegt innerhalb der vorgegebenen Solltoleranz. Die Anzahl
# der Schritte ist nur für ein nicht leeres Array gleich GetArrayLength(path)-1. Ein leeres
# `[]`-Array bedeutet, dass der vollständige gültige Pfad nicht abgerufen wurde (Ziel/Karte
# nicht erreichbar, Einschränkungen oder Suchbeschränkung). Wenn der Startpunkt bereits geeignet
# ist, wird ein Datensatz zurückgegeben und die Anzahl der Schritte beträgt 0. Der Teilpfad wird
# nicht zurückgegeben.

SUB Main()
    # Die ersten drei Werte sind die ursprünglichen Werte X/Y/Z; Die nächsten drei sind der Zweck.
    # map=WorldNum(), accuracyXY=0, accuracyZ=0 erfordern eine genaue Position. run=FALSE löst kein
    # Gehen aus.

    # Die ersten drei Werte sind die ursprünglichen Werte X/Y/Z; Die nächsten drei sind der Zweck.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, FALSE)
    IF GetArrayLength(path) > 0 THEN
        UO.Print('Steps: ' + STR(GetArrayLength(path) - 1))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die ersten drei Werte sind die ursprünglichen Werte X/Y/Z; Die nächsten drei sind der Zweck.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 erfordern eine genaue Position. run=FALSE löst kein Gehen aus.

### Alle Parameter mit Filtern

```vb
# Alle Parameter mit Filtern
#
# Berechnet ein Array des vollständigen Pfads zwischen zwei Punkten auf der Welt mit
# Höhenkontrolle und zusätzlichen Filtern.
#
# Array aus `[x,y,z]`-Datensätzen, jedes Feld ist Integer. `[0]` des äußeren Arrays ist der
# Ausgangspunkt; der letzte Eintrag liegt innerhalb der vorgegebenen Solltoleranz. Die Anzahl
# der Schritte ist nur für ein nicht leeres Array gleich GetArrayLength(path)-1. Ein leeres
# `[]`-Array bedeutet, dass der vollständige gültige Pfad nicht abgerufen wurde (Ziel/Karte
# nicht erreichbar, Einschränkungen oder Suchbeschränkung). Wenn der Startpunkt bereits geeignet
# ist, wird ein Datensatz zurückgegeben und die Anzahl der Schritte beträgt 0. Der Teilpfad wird
# nicht zurückgegeben.

SUB Main()
    # Ziel 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE bleibt ein Kompatibilitätsflag.
    # maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE,
    # allowDiagonal=FALSE. Das Array ist möglicherweise leer.
    # Der Türabstand ist eine Planungsannahme; Es gibt keine Garantie für Öffnung und Durchgang.

    # Ziel 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE bleibt ein Kompatibilitätsflag.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, TRUE, 80, 30, TRUE, FALSE, TRUE, FALSE)
    UO.Print('Points: ' + STR(GetArrayLength(path)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ziel 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE bleibt ein Kompatibilitätsflag.
- maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE, allowDiagonal=FALSE. Das Array ist möglicherweise leer.
- Der Türabstand ist eine Planungsannahme; Es gibt keine Garantie für Öffnung und Durchgang.

### Zuletzt erreichten Punkt lesen

```vb
# Zuletzt erreichten Punkt lesen
#
# Berechnet ein Array des vollständigen Pfads zwischen zwei Punkten auf der Welt mit
# Höhenkontrolle und zusätzlichen Filtern.
#
# Array aus `[x,y,z]`-Datensätzen, jedes Feld ist Integer. `[0]` des äußeren Arrays ist der
# Ausgangspunkt; der letzte Eintrag liegt innerhalb der vorgegebenen Solltoleranz. Die Anzahl
# der Schritte ist nur für ein nicht leeres Array gleich GetArrayLength(path)-1. Ein leeres
# `[]`-Array bedeutet, dass der vollständige gültige Pfad nicht abgerufen wurde (Ziel/Karte
# nicht erreichbar, Einschränkungen oder Suchbeschränkung). Wenn der Startpunkt bereits geeignet
# ist, wird ein Datensatz zurückgegeben und die Anzahl der Schritte beträgt 0. Der Teilpfad wird
# nicht zurückgegeben.

SUB Main()
    # accuracyXY=2/accuracyZ=5 löst den nächstgelegenen geeigneten Punkt auf; maxSteps=100.
    # last ist der letzte Eintrag des Plans, nicht die aktuelle Position des Charakters. Das Team
    # bewegt ihn nicht.

    # accuracyXY=2/accuracyZ=5 löst den nächstgelegenen geeigneten Punkt auf; maxSteps=100.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, FALSE, 100)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        VAR last = path[count - 1]
        UO.Print('X=' + STR(last[0]) + ' Y=' + STR(last[1]) + ' Z=' + STR(last[2]))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- accuracyXY=2/accuracyZ=5 löst den nächstgelegenen geeigneten Punkt auf; maxSteps=100.
- last ist der letzte Eintrag des Plans, nicht die aktuelle Position des Charakters. Das Team bewegt ihn nicht.

---

[ru](API-UO-GetPathArray3D) · [en](API-UO-GetPathArray3D-en) · [uk](API-UO-GetPathArray3D-uk) · [de](API-UO-GetPathArray3D-de) · [fr](API-UO-GetPathArray3D-fr) · [it](API-UO-GetPathArray3D-it) · [es](API-UO-GetPathArray3D-es) · [zh-tw](API-UO-GetPathArray3D-zh-tw) · [ja](API-UO-GetPathArray3D-ja) · [ko](API-UO-GetPathArray3D-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

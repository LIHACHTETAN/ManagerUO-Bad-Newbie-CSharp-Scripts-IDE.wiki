# UO.GetNextStepZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Berechnet die geschätzte Höhe der nächsten Stufe in der angegebenen Richtung.

## Genaue Syntax

```text
UO.GetNextStepZ(CurrX:Any, CurrY:Any, DestX:Any, DestY:Any, WorldNum:Any, CurrZ:Any) -> Integer
```

## Parameter

- `CurrX` — Ursprüngliche Welt X, normalerweise UO.GetX().
- `CurrY` — Ursprüngliche Welt Y, normalerweise UO.GetY().
- `DestX` — X-Ziel. Um einen bestimmten Schritt zu überprüfen, übergeben Sie eine angrenzende Zelle.
- `DestY` — Y-Ziel; zusammen mit DestX gibt die Richtung eines Schritts und nicht einer vollständigen Route an.
- `WorldNum` — Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.
- `CurrZ` — Anfangshöhe Z, normalerweise UO.GetZ(); Die geometrische Berechnung verwendet den Bereich -128..127.

## Rückgabewert

Integer – berechnetes Z des nächsten Schritts; 0 und negative Zahlen sind gültige Höhen. Wenn ein Charakter oder eine andere 0-Karte deaktiviert ist. Die Methode gibt die Prüfkomponente Z zurück, auch wenn sie nicht passierbar ist; Die Nummer selbst ist keine Bestätigung der Passage. Für Flagge und Höhe zusammen verwenden Sie IsWorldCellPassable und lesen Sie [0]/[1].

## Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder target aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flags und die Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.
- Die Berechnung macht keinen Schritt und öffnet keine Tür. Es prüft die lokale Geometrie; Der Server kann die tatsächliche Bewegung ablehnen. Wenn bridge kein Z zurückgibt, wird CurrZ verwendet.

### Interne Funktionen: vom Aufruf zum Ergebnis

Dies ist eine Kette echter C#-Clientmethoden. Die Namen interner Methoden sind keine zusätzlichen UO-Befehle. Der auszuführende Code und alle unterstützenden Verfahren werden unten angezeigt.

#### 1. ExecuteClientApiCompatibility

Branch GetNextStepZ analysiert sechs Argumente; wenn keine Verbindung besteht oder eine andere Karte 0 zurückgibt.

Überträgt CurrX/CurrY/CurrZ/DestX/DestY/WorldNum nach CheckWorldStep. Wählt [1], nicht [0]; Wenn das Ergebnis kurz ist, wird CurrZ zurückgegeben.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CheckWorldStep

Im Spielstream überprüft es die Karte/Pathfinder, bestimmt die Richtung anhand der Vorzeichen der Koordinatendifferenz und begrenzt den ursprünglichen Z auf den Bereich sbyte.

CanWalkForQuery berechnet die Nachbarzelle und Z; gibt [passable, z] zurück. Fehlende Karte/Pathfinder ergibt [0,CurrZ], passendes X/Y - [1,CurrZ].

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CheckWorldStep`.

#### 3. CanWalkForQuery

Testet einen einzelnen Übergang anhand lokaler Geometrieregeln, ohne einen Autopfad auszuführen.

Gibt die Passierbarkeit zurück und ändert X/Y/Z per Referenz. Die Prüfung erbt nicht den aktiven Skriptroutenfilter einer anderen Person.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalkForQuery`.

#### 4. GetChunk2

Ruft X/Y des Kartenblocks und das load-Flag ab. Überprüft beide Achsen vor der Berechnung des linearen Index; negative und zu große Koordinaten ergeben null.

Gibt den geladenen/wiederverwendeten Chunk oder null zurück. Wenn load=true einen Block von Ressourcen lesen kann; Beim Kaltlesen gibt es keine strikte Zeitgarantie.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

Beim Lesen wird der Charakter nicht bewegt und keine Befehle an den Server gesendet. Die Geometrie ändert sich zwischen Anfragen; Das resultierende Array ist das Ergebnis dieses Lesens und kein Abonnement für Änderungen.


## Beispiele

### Ermitteln Sie die geschätzte Höhe der Oststufe

```vb
# Ermitteln Sie die geschätzte Höhe der Oststufe
#
# Berechnet die geschätzte Höhe der nächsten Stufe in der angegebenen Richtung.
#
# Integer – berechnetes Z des nächsten Schritts; 0 und negative Zahlen sind gültige Höhen. Wenn
# ein Charakter oder eine andere 0-Karte deaktiviert ist. Die Methode gibt die Prüfkomponente Z
# zurück, auch wenn sie nicht passierbar ist; Die Nummer selbst ist keine Bestätigung der
# Passage. Für Flagge und Höhe zusammen verwenden Sie IsWorldCellPassable und lesen Sie [0]/[1].

SUB Main()
    # Sechs Parameter: ursprüngliches X/Y, benachbartes X/Y, Karte und ursprüngliches Z. nextZ –
    # Höhe, nicht TRUE/FALSE.

    # Sechs Parameter: ursprüngliches X/Y, benachbartes X/Y, Karte und ursprüngliches Z. nextZ – Höhe, nicht TRUE/FALSE.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z)
    UO.Print('Candidate Z: ' + CStr(nextZ))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Sechs Parameter: ursprüngliches X/Y, benachbartes X/Y, Karte und ursprüngliches Z. nextZ – Höhe, nicht TRUE/FALSE.

### Stellen Sie die Geländeflagge und die Höhe zusammen

```vb
# Stellen Sie die Geländeflagge und die Höhe zusammen
#
# Berechnet die geschätzte Höhe der nächsten Stufe in der angegebenen Richtung.
#
# Integer – berechnetes Z des nächsten Schritts; 0 und negative Zahlen sind gültige Höhen. Wenn
# ein Charakter oder eine andere 0-Karte deaktiviert ist. Die Methode gibt die Prüfkomponente Z
# zurück, auch wenn sie nicht passierbar ist; Die Nummer selbst ist keine Bestätigung der
# Passage. Für Flagge und Höhe zusammen verwenden Sie IsWorldCellPassable und lesen Sie [0]/[1].

SUB Main()
    # IsWorldCellPassable hat eine andere Reihenfolge von sieben Argumenten:
    # CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
    # Logisch 1/0 – nur stepResult[0]. stepResult[1] und das Ergebnis GetNextStepZ bleiben die Höhe.

    # IsWorldCellPassable hat eine andere Reihenfolge von sieben Argumenten: CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR stepResult = UO.IsWorldCellPassable(x, y, z, x + 1, y, z, UO.WorldNum())
    IF GetArrayLength(stepResult) = 2 THEN
        IF stepResult[0] = TRUE THEN
            UO.Print('Passable, Z: ' + CStr(stepResult[1]))
        ELSE
            UO.Print('Blocked')
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- IsWorldCellPassable hat eine andere Reihenfolge von sieben Argumenten: CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
- Logisch 1/0 – nur stepResult[0]. stepResult[1] und das Ergebnis GetNextStepZ bleiben die Höhe.

### Separate Abschaltung von der wahren Höhe 0

```vb
# Separate Abschaltung von der wahren Höhe 0
#
# Berechnet die geschätzte Höhe der nächsten Stufe in der angegebenen Richtung.
#
# Integer – berechnetes Z des nächsten Schritts; 0 und negative Zahlen sind gültige Höhen. Wenn
# ein Charakter oder eine andere 0-Karte deaktiviert ist. Die Methode gibt die Prüfkomponente Z
# zurück, auch wenn sie nicht passierbar ist; Die Nummer selbst ist keine Bestätigung der
# Passage. Für Flagge und Höhe zusammen verwenden Sie IsWorldCellPassable und lesen Sie [0]/[1].

SUB Main()
    # Der Anruf erfolgt nur, wenn eine bekannte Verbindung besteht. Zwischen Prüfen und Lesen kann
    # die Verbindung verloren gehen; Z=0 ist immer noch kein Erfolgscode.

    # Der Anruf erfolgt nur, wenn eine bekannte Verbindung besteht. Zwischen Prüfen und Lesen kann die Verbindung verloren gehen; Z=0 ist immer noch kein Erfolgscode.
    IF UO.Connected() = TRUE THEN
        VAR x = UO.GetX()
        VAR y = UO.GetY()
        VAR z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ())
        UO.Print('South candidate Z: ' + CStr(z))
    ELSE
        UO.Print('Character disconnected')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Anruf erfolgt nur, wenn eine bekannte Verbindung besteht. Zwischen Prüfen und Lesen kann die Verbindung verloren gehen; Z=0 ist immer noch kein Erfolgscode.

---

[ru](API-UO-GetNextStepZ) · [en](API-UO-GetNextStepZ-en) · [uk](API-UO-GetNextStepZ-uk) · [de](API-UO-GetNextStepZ-de) · [fr](API-UO-GetNextStepZ-fr) · [it](API-UO-GetNextStepZ-it) · [es](API-UO-GetNextStepZ-es) · [zh-tw](API-UO-GetNextStepZ-zh-tw) · [ja](API-UO-GetNextStepZ-ja) · [ko](API-UO-GetNextStepZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

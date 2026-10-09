# UO.MoveBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert die Richtung und Geschwindigkeit des Bootes an.

## Genaue Syntax

```text
UO.MoveBoat(Direction:Any, Speed:Any) -> Unit
```

## Parameter

- `Direction` — Integer, niederwertige 3-Bits legen die Richtung fest. 0..7: N, NE, E, SE, S, SW, W, NW.
- `Speed` — Integer, beschränkt auf 0..255 und reduziert auf byte; 0 – Stoppanforderung. Protokollcode, nicht Geschwindigkeit in Zellen/Sekunde.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)) auf. Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.
- Bewegt den Charakter nicht entlang Pathfinder, wartet nicht auf einen Schritt und gibt die Koordinaten des Bootes nicht zurück. Der Server kann die Anfrage ablehnen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert die Richtung und Geschwindigkeit des Bootes an.

Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)) auf. Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. MoveBoat

Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)) auf. Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `MoveBoat`.

Bewegt den Charakter nicht entlang Pathfinder, wartet nicht auf einen Schritt und gibt die Koordinaten des Bootes nicht zurück. Der Server kann die Anfrage ablehnen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert die Richtung und Geschwindigkeit des Bootes an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert die Richtung und Geschwindigkeit des Bootes an.

    # Fordert die Richtung und Geschwindigkeit des Bootes an.
    UO.MoveBoat(0, 1)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert die Richtung und Geschwindigkeit des Bootes an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert die Richtung und Geschwindigkeit des Bootes an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(direction&7) auf,
    # clamp(speed,0,255)). Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.

    # Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)) auf. Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.
    UO.MoveBoat(2, 1)
    UO.Wait(500)
    UO.StopBoat()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)) auf. Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert die Richtung und Geschwindigkeit des Bootes an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bewegt den Charakter nicht entlang Pathfinder, wartet nicht auf einen Schritt und gibt die Koordinaten des Bootes nicht zurück. Server
    # kann den Antrag ablehnen.

    # Bewegt den Charakter nicht entlang Pathfinder, wartet nicht auf einen Schritt und gibt die Koordinaten des Bootes nicht zurück. Der Server kann die Anfrage ablehnen.
    UO.MoveBoat(0, 0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bewegt den Charakter nicht entlang Pathfinder, wartet nicht auf einen Schritt und gibt die Koordinaten des Bootes nicht zurück. Der Server kann die Anfrage ablehnen.

---

[ru](API-UO-MoveBoat) · [en](API-UO-MoveBoat-en) · [uk](API-UO-MoveBoat-uk) · [de](API-UO-MoveBoat-de) · [fr](API-UO-MoveBoat-fr) · [it](API-UO-MoveBoat-it) · [es](API-UO-MoveBoat-es) · [zh-tw](API-UO-MoveBoat-zh-tw) · [ja](API-UO-MoveBoat-ja) · [ko](API-UO-MoveBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

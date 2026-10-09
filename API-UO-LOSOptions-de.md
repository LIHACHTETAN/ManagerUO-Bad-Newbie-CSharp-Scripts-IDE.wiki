# UO.LOSOptions

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest oder speichert die lokale Parametermaske LOS runtime.

## Genaue Syntax

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```

## Parameter

- `value` — Optional Integer; Kein Argument, schreibgeschützt. In diesem Thread werden der Bereich und einzelne Bits nicht überprüft. Das niedrigste Byte (value & 0xFF) wählt Algorithmus 1..4; andere Werte verwenden in CheckLosCell Algorithmus 3. 1/2 blockieren Wall und Impassable, 3 zusätzlich NoShoot, und 4 aktiviert NoShoot nur mit 0x200 und überspringt Window-Hindernisse nur mit 0x400. Bit 0x100 prüft bei jedem diagonalen Strahlschritt beide seitlichen Zellen, unabhängig vom Algorithmus. value=0 deaktiviert zusätzliche CheckLosCell-/Diagonalprüfungen, nicht BadLocations oder CheckWorldStep. 4+0x100+0x200+0x400 wählt custom mit allen drei Bits; der Setter speichert den ursprünglichen Integer, keinen normalisierten Algorithmus.

## Rückgabewert

Integer - state.LosOptions nach möglicher Aufzeichnung. Dies ist ein Parametercode/eine Parametermaske, nicht Boolean und nicht das Ergebnis einer Sichtbarkeitsprüfung.

## Verhalten

- ExecuteClientApiCompatibility weist state.LosOptions zu, wenn ein Argument angegeben wird, und gibt dasselbe Feld zurück. Der Aufruf führt CheckLOS nicht aus und überprüft keine Wände.
- Die Einstellung gehört zu runtime. Es garantiert keine Serversichtbarkeit und ist keine Möglichkeit, durch Hindernisse zu navigieren.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.
- Das niedrigste Byte (value & 0xFF) wählt Algorithmus 1..4; andere Werte verwenden in CheckLosCell Algorithmus 3. 1/2 blockieren Wall und Impassable, 3 zusätzlich NoShoot, und 4 aktiviert NoShoot nur mit 0x200 und überspringt Window-Hindernisse nur mit 0x400. Bit 0x100 prüft bei jedem diagonalen Strahlschritt beide seitlichen Zellen, unabhängig vom Algorithmus. value=0 deaktiviert zusätzliche CheckLosCell-/Diagonalprüfungen, nicht BadLocations oder CheckWorldStep. 4+0x100+0x200+0x400 wählt custom mit allen drei Bits; der Setter speichert den ursprünglichen Integer, keinen normalisierten Algorithmus.
- Ein Strahl mit Länge >0 liest nur die geladene _world.Map/World.Map: CheckWorldStep benötigt WorldNum == _world.MapIndex und einen lebenden Player.Pathfinder. Andere Facets werden nicht geladen/abgefragt; fehlende Karte/Spieler/Pathfinder oder unpassierbarer Schritt: 0. Bei gleichen X/Y entfällt die Zellschleife: X/Y in 0..65535, WorldNum in 0..255 und abs(Zfrom-Zto)<=20 liefern 1 sogar ohne Karte oder bei anderer Kartennummer. Das beweist keine Geometrie/Erreichbarkeit. Es ist eine lokale Prüfung, keine Server-LOS-Entscheidung.
- CheckLosCell durchsucht geladene Land/Static/Multi/Item einer Zelle. Impassable Land blockiert bei abs(rayZ-land.Z)<=20. Static/Multi/Item-Flags gelten in tile.Z-2 .. tile.Z+max(1,Height)+2; erlaubte custom Window werden vor Wall/Impassable/NoShoot übersprungen. Der XY-Strahl nutzt Bresenham, maximal 4096 Schritte. Z folgt CheckWorldStep-Oberflächen statt linearer Interpolation zu Zto; Endtoleranz 20.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest oder speichert die lokale Parametermaske LOS runtime.

Integer - state.LosOptions nach möglicher Aufzeichnung. Dies ist ein Parametercode/eine Parametermaske, nicht Boolean und nicht das Ergebnis einer Sichtbarkeitsprüfung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

Das niedrigste Byte (value & 0xFF) wählt Algorithmus 1..4; andere Werte verwenden in CheckLosCell Algorithmus 3. 1/2 blockieren Wall und Impassable, 3 zusätzlich NoShoot, und 4 aktiviert NoShoot nur mit 0x200 und überspringt Window-Hindernisse nur mit 0x400. Bit 0x100 prüft bei jedem diagonalen Strahlschritt beide seitlichen Zellen, unabhängig vom Algorithmus. value=0 deaktiviert zusätzliche CheckLosCell-/Diagonalprüfungen, nicht BadLocations oder CheckWorldStep. 4+0x100+0x200+0x400 wählt custom mit allen drei Bits; der Setter speichert den ursprünglichen Integer, keinen normalisierten Algorithmus.

Ein Strahl mit Länge >0 liest nur die geladene _world.Map/World.Map: CheckWorldStep benötigt WorldNum == _world.MapIndex und einen lebenden Player.Pathfinder. Andere Facets werden nicht geladen/abgefragt; fehlende Karte/Spieler/Pathfinder oder unpassierbarer Schritt: 0. Bei gleichen X/Y entfällt die Zellschleife: X/Y in 0..65535, WorldNum in 0..255 und abs(Zfrom-Zto)<=20 liefern 1 sogar ohne Karte oder bei anderer Kartennummer. Das beweist keine Geometrie/Erreichbarkeit. Es ist eine lokale Prüfung, keine Server-LOS-Entscheidung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

Ein Strahl mit Länge >0 liest nur die geladene _world.Map/World.Map: CheckWorldStep benötigt WorldNum == _world.MapIndex und einen lebenden Player.Pathfinder. Andere Facets werden nicht geladen/abgefragt; fehlende Karte/Spieler/Pathfinder oder unpassierbarer Schritt: 0. Bei gleichen X/Y entfällt die Zellschleife: X/Y in 0..65535, WorldNum in 0..255 und abs(Zfrom-Zto)<=20 liefern 1 sogar ohne Karte oder bei anderer Kartennummer. Das beweist keine Geometrie/Erreichbarkeit. Es ist eine lokale Prüfung, keine Server-LOS-Entscheidung.

CheckLosCell durchsucht geladene Land/Static/Multi/Item einer Zelle. Impassable Land blockiert bei abs(rayZ-land.Z)<=20. Static/Multi/Item-Flags gelten in tile.Z-2 .. tile.Z+max(1,Height)+2; erlaubte custom Window werden vor Wall/Impassable/NoShoot übersprungen. Der XY-Strahl nutzt Bresenham, maximal 4096 Schritte. Z folgt CheckWorldStep-Oberflächen statt linearer Interpolation zu Zto; Endtoleranz 20.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CheckWorldStep`.

#### 4. CheckLosCell

Das niedrigste Byte (value & 0xFF) wählt Algorithmus 1..4; andere Werte verwenden in CheckLosCell Algorithmus 3. 1/2 blockieren Wall und Impassable, 3 zusätzlich NoShoot, und 4 aktiviert NoShoot nur mit 0x200 und überspringt Window-Hindernisse nur mit 0x400. Bit 0x100 prüft bei jedem diagonalen Strahlschritt beide seitlichen Zellen, unabhängig vom Algorithmus. value=0 deaktiviert zusätzliche CheckLosCell-/Diagonalprüfungen, nicht BadLocations oder CheckWorldStep. 4+0x100+0x200+0x400 wählt custom mit allen drei Bits; der Setter speichert den ursprünglichen Integer, keinen normalisierten Algorithmus.

CheckLosCell durchsucht geladene Land/Static/Multi/Item einer Zelle. Impassable Land blockiert bei abs(rayZ-land.Z)<=20. Static/Multi/Item-Flags gelten in tile.Z-2 .. tile.Z+max(1,Height)+2; erlaubte custom Window werden vor Wall/Impassable/NoShoot übersprungen. Der XY-Strahl nutzt Bresenham, maximal 4096 Schritte. Z folgt CheckWorldStep-Oberflächen statt linearer Interpolation zu Zto; Endtoleranz 20.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CheckLosCell`.

Die Einstellung gehört zu runtime. Es garantiert keine Serversichtbarkeit und ist keine Möglichkeit, durch Hindernisse zu navigieren.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest oder speichert die lokale Parametermaske LOS runtime.
#
# Integer - state.LosOptions nach möglicher Aufzeichnung. Dies ist ein Parametercode/eine Parametermaske, nicht Boolean und nicht
# Ergebnis der Sichtbarkeitsprüfung.

Sub Main()
    # Liest oder speichert die lokale Parametermaske LOS runtime.

    # Liest oder speichert die lokale Parametermaske LOS runtime.
    UO.Print(UO.LOSOptions())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest oder speichert die lokale Parametermaske LOS runtime.

### Explizite Option

```vb
# Explizite Option
#
# Liest oder speichert die lokale Parametermaske LOS runtime.
#
# Integer - state.LosOptions nach möglicher Aufzeichnung. Dies ist ein Parametercode/eine Parametermaske, nicht Boolean und nicht
# Ergebnis der Sichtbarkeitsprüfung.

Sub Main()
    # ExecuteClientApiCompatibility weist state.LosOptions ein gegebenes Argument zu und gibt zurück
    # das ist das gleiche Feld. Der Aufruf führt CheckLOS nicht aus und überprüft keine Wände.

    # ExecuteClientApiCompatibility weist state.LosOptions zu, wenn ein Argument angegeben wird, und gibt dasselbe Feld zurück. Der Aufruf führt CheckLOS nicht aus und überprüft keine Wände.
    Dim before = UO.LOSOptions()
    UO.Print(UO.LOSOptions(0))
    UO.LOSOptions(before)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteClientApiCompatibility weist state.LosOptions zu, wenn ein Argument angegeben wird, und gibt dasselbe Feld zurück. Der Aufruf führt CheckLOS nicht aus und überprüft keine Wände.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest oder speichert die lokale Parametermaske LOS runtime.
#
# Integer - state.LosOptions nach möglicher Aufzeichnung. Dies ist ein Parametercode/eine Parametermaske, nicht Boolean und nicht
# Ergebnis der Sichtbarkeitsprüfung.

Sub Main()
    # Die Einstellung gehört zu runtime. Es garantiert keine Serversichtbarkeit und ist keine Methode
    # sich durch Hindernisse bewegen.

    # Die Einstellung gehört zu runtime. Es garantiert keine Serversichtbarkeit und ist keine Möglichkeit, durch Hindernisse zu navigieren.
    Dim original = UO.LOSOptions()
    UO.LOSOptions(original)
    UO.Print(UO.LOSOptions() = original)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Einstellung gehört zu runtime. Es garantiert keine Serversichtbarkeit und ist keine Möglichkeit, durch Hindernisse zu navigieren.

---

[ru](API-UO-LOSOptions) · [en](API-UO-LOSOptions-en) · [uk](API-UO-LOSOptions-uk) · [de](API-UO-LOSOptions-de) · [fr](API-UO-LOSOptions-fr) · [it](API-UO-LOSOptions-it) · [es](API-UO-LOSOptions-es) · [zh-tw](API-UO-LOSOptions-zh-tw) · [ja](API-UO-LOSOptions-ja) · [ko](API-UO-LOSOptions-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

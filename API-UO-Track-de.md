# UO.Track

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Setzt oder entfernt einen lokalen Richtungspfeil zum Rückkehrpunkt. Kein Tracking-Skill, keine Kreaturensuche und keine Bewegung.

## Genaue Syntax

```text
UO.Track() -> Unit
UO.Track(flag:Any) -> Unit
UO.Track(flagRaw:Any, x:Any, y:Any) -> Unit
```

## Parameter

- `flag` — 0 entfernt, jeder andere Integer zeigt den lokalen Pfeil. Track() und Track(1) markieren aktuelle X/Y; Track(1,x,y) die Zielstelle, Track(0,x,y) ignoriert Koordinaten. Keine registrierte Form mit zwei Argumenten.
- `flagRaw` — 0 entfernt, jeder andere Integer zeigt den lokalen Pfeil. Track() und Track(1) markieren aktuelle X/Y; Track(1,x,y) die Zielstelle, Track(0,x,y) ignoriert Koordinaten. Keine registrierte Form mit zwei Argumenten.
- `x` — Zellenkoordinaten der aktuellen Karte, keine Pixel. Kein Z/Kartenargument. Gültige Stelle wählen; keine Prüfung der Begehbarkeit, Route oder bewegten Ziele.
- `y` — Zellenkoordinaten der aktuellen Karte, keine Pixel. Kein Z/Kartenargument. Gültige Stelle wählen; keine Prüfung der Begehbarkeit, Route oder bewegten Ziele.

## Rückgabewert

Unit: kein Wert, Boolean oder Bewegungserfolg. Nur der lokale Marker ändert sich.

## Verhalten

- Track(0) entfernt keinen Serverpfeil. Marker bleiben ohne Grafik erhalten und erscheinen beim Öffnen. Grafikschließen erhält sie, Trennung löscht sie. Der Server kann seinen Pfeil versetzen/entfernen. Koordinaten beweisen keine Erreichbarkeit.
- Zellenkoordinaten der aktuellen Karte, keine Pixel. Kein Z/Kartenargument. Gültige Stelle wählen; keine Prüfung der Begehbarkeit, Route oder bewegten Ziele.
- 0 entfernt, jeder andere Integer zeigt den lokalen Pfeil. Track() und Track(1) markieren aktuelle X/Y; Track(1,x,y) die Zielstelle, Track(0,x,y) ignoriert Koordinaten. Keine registrierte Form mit zwei Argumenten.

### Interne Funktionen: vom Aufruf zum Ergebnis

SessionCharacterPanels prüft vollständige Pakete und speichert Datensätze im Sitzungsthread. Die Bridge liest ohne Grafik. GetProfile sendet 0xB8 und wartet bis 3 Sekunden in 25-ms-Schritten. Track ändert einen separaten Marker. ProfileGump/QuestArrowGump zeigen diese Daten. Pfeile zählen nicht zu GetGumpsCount.

#### 1. Track

Setzt oder entfernt einen lokalen Richtungspfeil zum Rückkehrpunkt. Kein Tracking-Skill, keine Kreaturensuche und keine Bewegung.

Unit: kein Wert, Boolean oder Bewegungserfolg. Nur der lokale Marker ändert sich.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Track`.

#### 2. SessionCharacterPanels

Track(0) entfernt keinen Serverpfeil. Marker bleiben ohne Grafik erhalten und erscheinen beim Öffnen. Grafikschließen erhält sie, Trennung löscht sie. Der Server kann seinen Pfeil versetzen/entfernen. Koordinaten beweisen keine Erreichbarkeit.

SessionCharacterPanels prüft vollständige Pakete und speichert Datensätze im Sitzungsthread. Die Bridge liest ohne Grafik. GetProfile sendet 0xB8 und wartet bis 3 Sekunden in 25-ms-Schritten. Track ändert einen separaten Marker. ProfileGump/QuestArrowGump zeigen diese Daten. Pfeile zählen nicht zu GetGumpsCount.

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; Funktion `SessionCharacterPanels`.

Unit: kein Wert, Boolean oder Bewegungserfolg. Nur der lokale Marker ändert sich.


## Beispiele

### Direkte Anwendung

```vb
# Direkte Anwendung
#
# Setzt oder entfernt einen lokalen Richtungspfeil zum Rückkehrpunkt. Kein Tracking-Skill, keine
# Kreaturensuche und keine Bewegung.
#
# Unit: kein Wert, Boolean oder Bewegungserfolg. Nur der lokale Marker ändert sich.

SUB Main()
    # Track() merkt den aktuellen Rückkehrpunkt und folgt nicht der Figur.

    UO.Track()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Track() merkt den aktuellen Rückkehrpunkt und folgt nicht der Figur.

### Bedingung im Spiel

```vb
# Bedingung im Spiel
#
# Setzt oder entfernt einen lokalen Richtungspfeil zum Rückkehrpunkt. Kein Tracking-Skill, keine
# Kreaturensuche und keine Bewegung.
#
# Unit: kein Wert, Boolean oder Bewegungserfolg. Nur der lokale Marker ändert sich.

SUB Main()
    # Markiert 1450,1690; innerhalb einer Zelle entfernt Track(0) den Marker. Eigene Koordinaten
    # einsetzen.

    VAR x = 1450
    VAR y = 1690
    UO.Track(1, x, y)
    IF UO.GetDistance(x, y) <= 1 THEN
        UO.Track(0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Markiert 1450,1690; innerhalb einer Zelle entfernt Track(0) den Marker. Eigene Koordinaten einsetzen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Setzt oder entfernt einen lokalen Richtungspfeil zum Rückkehrpunkt. Kein Tracking-Skill, keine
# Kreaturensuche und keine Bewegung.
#
# Unit: kein Wert, Boolean oder Bewegungserfolg. Nur der lokale Marker ändert sich.

SUB Main()
    # MarkIfDistant markiert nur Ziele weiter als zwei Zellen, sonst entfernt es den Marker. Keine
    # Bewegung/Ankunftswarteschleife.

    MarkIfDistant(1450, 1690)
END SUB

SUB MarkIfDistant(x, y)
    IF UO.GetDistance(x, y) > 2 THEN
        UO.Track(1, x, y)
    ELSE
        UO.Track(0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- MarkIfDistant markiert nur Ziele weiter als zwei Zellen, sonst entfernt es den Marker. Keine Bewegung/Ankunftswarteschleife.

---

[ru](API-UO-Track) · [en](API-UO-Track-en) · [uk](API-UO-Track-uk) · [de](API-UO-Track-de) · [fr](API-UO-Track-fr) · [it](API-UO-Track-it) · [es](API-UO-Track-es) · [zh-tw](API-UO-Track-zh-tw) · [ja](API-UO-Track-ja) · [ko](API-UO-Track-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

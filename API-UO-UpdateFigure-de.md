# UO.UpdateFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.

## Genaue Syntax

```text
UO.UpdateFigure(FigureID:Any, figure:Any) -> Any
```

## Parameter

- `FigureID` — Integer ID bis state.MapFigures, resultierend aus AddFigure. Unbekannter ID ergibt 0.
- `figure` — Array oder eine Zeichenfolge mit |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Mindestens erste numerische Felder 9; worldNum ist standardmäßig die aktuelle Karte, text ist standardmäßig leer.
- `figure[0] (kind)` — kind muss 0..4, coord 0..1 und FigureID positiv sein. WorldMapGump.SetYokoMapFigure liefert sonst 0.
- `figure[1] (coord)` — kind muss 0..4, coord 0..1 und FigureID positiv sein. WorldMapGump.SetYokoMapFigure liefert sonst 0.

## Rückgabewert

Integer Boolean: 1 – das Parsen war erfolgreich und bridge.SetMapFigure gab ein Ergebnis ungleich Null zurück, woraufhin der Datensatz aktualisiert wurde; 0 – kein ID, Struktur-/numerischer Textfeldfehler oder bridge fehlgeschlagen.

## Verhalten

- TryMapFigureArg akzeptiert Array oder |String. Die ersten 9-Felder werden konvertiert; Numerischer Text wird von TryStr2Int geprüft. Nicht unterstützte Ansichts-/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript unterbrechen.
- Wenn bridge fehlschlägt, wird der vorhandene runtime-Datensatz nicht ersetzt. Bei Erfolg wird SerializeMapFigure mit numerischen Feldern und Text 10 gespeichert. Die Figur ist nur lokal, kein Serverelement.
- kind: 0 Linie, 1 Ellipse (32 Kontursegmente), 2 Rechteckkontur, 3 Pfeil, 4 Text. coord=0 transformiert Weltkoordinaten auf die Karte; coord=1 nutzt Pixel relativ zum Zeichenbereich. x1/y1 und x2/y2 sind Enden/Grenzen; bei Weltpfeilen setzt x2=y2=0 den Start auf Player und das Ziel auf x1/y1. color ist 0x00BBGGRR (niedrigstes Byte Rot) für Konturen. brushColor/brushStyle werden gespeichert, aber nicht gerendert; keine Füllung. worldNum<0 zeigt auf jeder Karte, sonst nur auf der angegebenen. Text nutzt die Kartenschrift am ersten Punkt (+3 Pixel bei anderen Formen), nicht die Konturfarbe.
- WorldMapGump speichert Zeichnungen in einem statischen prozesslokalen Wörterbuch. Skripte/Chat/Makros einer Welt/eines Profils teilen GetPersistentState und den ID-Zähler; getrennte Manager-Prozesse teilen keine Zeichnungen. World.Clear/YokoScripts.Clear und das Laden des Profilzustands löschen oder restaurieren dieses Wörterbuch nicht (nur UserStatics werden restauriert). Zeichnungen können einen Welt-/Profilwechsel im selben Prozess entsprechend worldNum überleben; ein neuer Zustand kann vorhandene Zeichnungs-IDs erneut vergeben. ClearFigures löscht Zeichnungen und aktuelle Zustandsdaten ausdrücklich. Erfolg bedeutet gespeicherte/entfernte Daten, keine Anzeigeprüfung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.

TryMapFigureArg akzeptiert Array oder |String. Die ersten 9-Felder werden konvertiert; Numerischer Text wird von TryStr2Int geprüft. Nicht unterstützte Ansichts-/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript unterbrechen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. TryMapFigureArg

TryMapFigureArg akzeptiert Array oder |String. Die ersten 9-Felder werden konvertiert; Numerischer Text wird von TryStr2Int geprüft. Nicht unterstützte Ansichts-/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript unterbrechen.

Wenn bridge fehlschlägt, wird der vorhandene runtime-Datensatz nicht ersetzt. Bei Erfolg wird SerializeMapFigure mit numerischen Feldern und Text 10 gespeichert. Die Figur ist nur lokal, kein Serverelement.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TryMapFigureArg`.

#### 3. SetMapFigure

Wenn bridge fehlschlägt, wird der vorhandene runtime-Datensatz nicht ersetzt. Bei Erfolg wird SerializeMapFigure mit numerischen Feldern und Text 10 gespeichert. Die Figur ist nur lokal, kein Serverelement.

Integer Boolean: 1 – das Parsen war erfolgreich und bridge.SetMapFigure gab ein Ergebnis ungleich Null zurück, woraufhin der Datensatz aktualisiert wurde; 0 – kein ID, Struktur-/numerischer Textfeldfehler oder bridge fehlgeschlagen.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetMapFigure`.

#### 4. DrawYokoMapFigures

kind: 0 Linie, 1 Ellipse (32 Kontursegmente), 2 Rechteckkontur, 3 Pfeil, 4 Text. coord=0 transformiert Weltkoordinaten auf die Karte; coord=1 nutzt Pixel relativ zum Zeichenbereich. x1/y1 und x2/y2 sind Enden/Grenzen; bei Weltpfeilen setzt x2=y2=0 den Start auf Player und das Ziel auf x1/y1. color ist 0x00BBGGRR (niedrigstes Byte Rot) für Konturen. brushColor/brushStyle werden gespeichert, aber nicht gerendert; keine Füllung. worldNum<0 zeigt auf jeder Karte, sonst nur auf der angegebenen. Text nutzt die Kartenschrift am ersten Punkt (+3 Pixel bei anderen Formen), nicht die Konturfarbe.

kind: 0 Linie, 1 Ellipse (32 Kontursegmente), 2 Rechteckkontur, 3 Pfeil, 4 Text. coord=0 transformiert Weltkoordinaten auf die Karte; coord=1 nutzt Pixel relativ zum Zeichenbereich. x1/y1 und x2/y2 sind Enden/Grenzen; bei Weltpfeilen setzt x2=y2=0 den Start auf Player und das Ziel auf x1/y1. color ist 0x00BBGGRR (niedrigstes Byte Rot) für Konturen. brushColor/brushStyle werden gespeichert, aber nicht gerendert; keine Füllung. worldNum<0 zeigt auf jeder Karte, sonst nur auf der angegebenen. Text nutzt die Kartenschrift am ersten Punkt (+3 Pixel bei anderen Formen), nicht die Konturfarbe.

Projektquelle: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; Funktion `DrawYokoMapFigures`.

#### 5. YokoFigureColor

kind: 0 Linie, 1 Ellipse (32 Kontursegmente), 2 Rechteckkontur, 3 Pfeil, 4 Text. coord=0 transformiert Weltkoordinaten auf die Karte; coord=1 nutzt Pixel relativ zum Zeichenbereich. x1/y1 und x2/y2 sind Enden/Grenzen; bei Weltpfeilen setzt x2=y2=0 den Start auf Player und das Ziel auf x1/y1. color ist 0x00BBGGRR (niedrigstes Byte Rot) für Konturen. brushColor/brushStyle werden gespeichert, aber nicht gerendert; keine Füllung. worldNum<0 zeigt auf jeder Karte, sonst nur auf der angegebenen. Text nutzt die Kartenschrift am ersten Punkt (+3 Pixel bei anderen Formen), nicht die Konturfarbe.

kind: 0 Linie, 1 Ellipse (32 Kontursegmente), 2 Rechteckkontur, 3 Pfeil, 4 Text. coord=0 transformiert Weltkoordinaten auf die Karte; coord=1 nutzt Pixel relativ zum Zeichenbereich. x1/y1 und x2/y2 sind Enden/Grenzen; bei Weltpfeilen setzt x2=y2=0 den Start auf Player und das Ziel auf x1/y1. color ist 0x00BBGGRR (niedrigstes Byte Rot) für Konturen. brushColor/brushStyle werden gespeichert, aber nicht gerendert; keine Füllung. worldNum<0 zeigt auf jeder Karte, sonst nur auf der angegebenen. Text nutzt die Kartenschrift am ersten Punkt (+3 Pixel bei anderen Formen), nicht die Konturfarbe.

Projektquelle: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; Funktion `YokoFigureColor`.

#### 6. GetPersistentState

WorldMapGump speichert Zeichnungen in einem statischen prozesslokalen Wörterbuch. Skripte/Chat/Makros einer Welt/eines Profils teilen GetPersistentState und den ID-Zähler; getrennte Manager-Prozesse teilen keine Zeichnungen. World.Clear/YokoScripts.Clear und das Laden des Profilzustands löschen oder restaurieren dieses Wörterbuch nicht (nur UserStatics werden restauriert). Zeichnungen können einen Welt-/Profilwechsel im selben Prozess entsprechend worldNum überleben; ein neuer Zustand kann vorhandene Zeichnungs-IDs erneut vergeben. ClearFigures löscht Zeichnungen und aktuelle Zustandsdaten ausdrücklich. Erfolg bedeutet gespeicherte/entfernte Daten, keine Anzeigeprüfung.

WorldMapGump speichert Zeichnungen in einem statischen prozesslokalen Wörterbuch. Skripte/Chat/Makros einer Welt/eines Profils teilen GetPersistentState und den ID-Zähler; getrennte Manager-Prozesse teilen keine Zeichnungen. World.Clear/YokoScripts.Clear und das Laden des Profilzustands löschen oder restaurieren dieses Wörterbuch nicht (nur UserStatics werden restauriert). Zeichnungen können einen Welt-/Profilwechsel im selben Prozess entsprechend worldNum überleben; ein neuer Zustand kann vorhandene Zeichnungs-IDs erneut vergeben. ClearFigures löscht Zeichnungen und aktuelle Zustandsdaten ausdrücklich. Erfolg bedeutet gespeicherte/entfernte Daten, keine Anzeigeprüfung.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `GetPersistentState`.

#### 7. SetYokoMapFigure

kind muss 0..4, coord 0..1 und FigureID positiv sein. WorldMapGump.SetYokoMapFigure liefert sonst 0.

kind muss 0..4, coord 0..1 und FigureID positiv sein. WorldMapGump.SetYokoMapFigure liefert sonst 0.

Projektquelle: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; Funktion `SetYokoMapFigure`.

Wenn bridge fehlschlägt, wird der vorhandene runtime-Datensatz nicht ersetzt. Bei Erfolg wird SerializeMapFigure mit numerischen Feldern und Text 10 gespeichert. Die Figur ist nur lokal, kein Serverelement.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.
#
# Integer Boolean: 1 – die Analyse war erfolgreich und bridge.SetMapFigure hat danach ein Ergebnis ungleich Null zurückgegeben
# warum der Eintrag aktualisiert wurde; 0 – kein ID, Struktur-/numerischer Textfeldfehler oder bridge
# abgelehnt.

Sub Main()
    # Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.

    # Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.
    Dim figure(8)
    figure[0] = 0
    figure[1] = 0
    figure[2] = 100
    figure[3] = 100
    figure[4] = 101
    figure[5] = 101
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.

### Explizite Option

```vb
# Explizite Option
#
# Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.
#
# Integer Boolean: 1 – die Analyse war erfolgreich und bridge.SetMapFigure hat danach ein Ergebnis ungleich Null zurückgegeben
# warum der Eintrag aktualisiert wurde; 0 – kein ID, Struktur-/numerischer Textfeldfehler oder bridge
# abgelehnt.

Sub Main()
    # TryMapFigureArg akzeptiert Array oder |String. Die ersten 9-Felder werden konvertiert; numerischer Text
    # TryStr2Int wird geprüft. Nicht unterstützte Ansicht/Kurzeintrag – 0, Konvertierungsfehler
    # andere Typen können das Skript unterbrechen.

    # TryMapFigureArg akzeptiert Array oder |String. Die ersten 9-Felder werden konvertiert; Numerischer Text wird von TryStr2Int geprüft. Nicht unterstützte Ansichts-/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript unterbrechen.
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.UpdateFigure(id, figure))
        UO.RemoveFigure(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- TryMapFigureArg akzeptiert Array oder |String. Die ersten 9-Felder werden konvertiert; Numerischer Text wird von TryStr2Int geprüft. Nicht unterstützte Ansichts-/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript unterbrechen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.
#
# Integer Boolean: 1 – die Analyse war erfolgreich und bridge.SetMapFigure hat danach ein Ergebnis ungleich Null zurückgegeben
# warum der Eintrag aktualisiert wurde; 0 – kein ID, Struktur-/numerischer Textfeldfehler oder bridge
# abgelehnt.

Sub Main()
    # Wenn bridge fehlschlägt, wird der vorhandene runtime-Datensatz nicht ersetzt. Bei Erfolg wird gespeichert
    # SerializeMapFigure mit numerischen Feldern und Text 10. Die Zahl ist nur lokal, nicht serverseitig
    # Thema.

    # Wenn bridge fehlschlägt, wird der vorhandene runtime-Datensatz nicht ersetzt. Bei Erfolg wird SerializeMapFigure mit numerischen Feldern und Text 10 gespeichert. Die Figur ist nur lokal, kein Serverelement.
    Dim figure = "0|0|100|100|101|101|0|0|0"
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Wenn bridge fehlschlägt, wird der vorhandene runtime-Datensatz nicht ersetzt. Bei Erfolg wird SerializeMapFigure mit numerischen Feldern und Text 10 gespeichert. Die Figur ist nur lokal, kein Serverelement.

---

[ru](API-UO-UpdateFigure) · [en](API-UO-UpdateFigure-en) · [uk](API-UO-UpdateFigure-uk) · [de](API-UO-UpdateFigure-de) · [fr](API-UO-UpdateFigure-fr) · [it](API-UO-UpdateFigure-it) · [es](API-UO-UpdateFigure-es) · [zh-tw](API-UO-UpdateFigure-zh-tw) · [ja](API-UO-UpdateFigure-ja) · [ko](API-UO-UpdateFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

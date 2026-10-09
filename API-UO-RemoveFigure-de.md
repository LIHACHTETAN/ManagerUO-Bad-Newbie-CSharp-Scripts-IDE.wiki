# UO.RemoveFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht eine lokale Kartenfigur anhand ihres ID.

## Genaue Syntax

```text
UO.RemoveFigure(FigureID:Any) -> Any
```

## Parameter

- `FigureID` — Integer ID, zurückgegeben von AddFigure. Dies ist weder ein serial- noch ein ID gump-Artikel.

## Rückgabewert

Integer – das Ergebnis von bridge.RemoveMapFigure: 1/0 basierend auf der Anwesenheit einer entfernten Figur. Der Runtime-Datensatz wird unabhängig vom Ergebnis von bridge gelöscht.

## Verhalten

- Ruft zuerst bridge.RemoveMapFigure auf, dann state.MapFigures.Remove(id) und gibt dann das Ergebnis bridge zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.
- Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrie ändern sich nicht.
- WorldMapGump speichert Zeichnungen in einem statischen prozesslokalen Wörterbuch. Skripte/Chat/Makros einer Welt/eines Profils teilen GetPersistentState und den ID-Zähler; getrennte Manager-Prozesse teilen keine Zeichnungen. World.Clear/YokoScripts.Clear und das Laden des Profilzustands löschen oder restaurieren dieses Wörterbuch nicht (nur UserStatics werden restauriert). Zeichnungen können einen Welt-/Profilwechsel im selben Prozess entsprechend worldNum überleben; ein neuer Zustand kann vorhandene Zeichnungs-IDs erneut vergeben. ClearFigures löscht Zeichnungen und aktuelle Zustandsdaten ausdrücklich. Erfolg bedeutet gespeicherte/entfernte Daten, keine Anzeigeprüfung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Löscht eine lokale Kartenfigur anhand ihres ID.

Ruft zuerst bridge.RemoveMapFigure auf, dann state.MapFigures.Remove(id) und gibt dann das Ergebnis bridge zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. RemoveMapFigure

Ruft zuerst bridge.RemoveMapFigure auf, dann state.MapFigures.Remove(id) und gibt dann das Ergebnis bridge zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.

Integer – das Ergebnis von bridge.RemoveMapFigure: 1/0 basierend auf der Anwesenheit einer entfernten Figur. Der Runtime-Datensatz wird unabhängig vom Ergebnis von bridge gelöscht.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RemoveMapFigure`.

#### 3. GetPersistentState

WorldMapGump speichert Zeichnungen in einem statischen prozesslokalen Wörterbuch. Skripte/Chat/Makros einer Welt/eines Profils teilen GetPersistentState und den ID-Zähler; getrennte Manager-Prozesse teilen keine Zeichnungen. World.Clear/YokoScripts.Clear und das Laden des Profilzustands löschen oder restaurieren dieses Wörterbuch nicht (nur UserStatics werden restauriert). Zeichnungen können einen Welt-/Profilwechsel im selben Prozess entsprechend worldNum überleben; ein neuer Zustand kann vorhandene Zeichnungs-IDs erneut vergeben. ClearFigures löscht Zeichnungen und aktuelle Zustandsdaten ausdrücklich. Erfolg bedeutet gespeicherte/entfernte Daten, keine Anzeigeprüfung.

WorldMapGump speichert Zeichnungen in einem statischen prozesslokalen Wörterbuch. Skripte/Chat/Makros einer Welt/eines Profils teilen GetPersistentState und den ID-Zähler; getrennte Manager-Prozesse teilen keine Zeichnungen. World.Clear/YokoScripts.Clear und das Laden des Profilzustands löschen oder restaurieren dieses Wörterbuch nicht (nur UserStatics werden restauriert). Zeichnungen können einen Welt-/Profilwechsel im selben Prozess entsprechend worldNum überleben; ein neuer Zustand kann vorhandene Zeichnungs-IDs erneut vergeben. ClearFigures löscht Zeichnungen und aktuelle Zustandsdaten ausdrücklich. Erfolg bedeutet gespeicherte/entfernte Daten, keine Anzeigeprüfung.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `GetPersistentState`.

Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrie ändern sich nicht.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Löscht eine lokale Kartenfigur anhand ihres ID.
#
# Integer – das Ergebnis von bridge.RemoveMapFigure: 1/0 basierend auf der Anwesenheit einer entfernten Figur. Runtime-Datensatz
# wird unabhängig vom Ergebnis von bridge gelöscht.

Sub Main()
    # Löscht eine lokale Kartenfigur anhand ihres ID.

    # Löscht eine lokale Kartenfigur anhand ihres ID.
    UO.Print(UO.RemoveFigure(1))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Löscht eine lokale Kartenfigur anhand ihres ID.

### Explizite Option

```vb
# Explizite Option
#
# Löscht eine lokale Kartenfigur anhand ihres ID.
#
# Integer – das Ergebnis von bridge.RemoveMapFigure: 1/0 basierend auf der Anwesenheit einer entfernten Figur. Runtime-Datensatz
# wird unabhängig vom Ergebnis von bridge gelöscht.

Sub Main()
    # Ruft zuerst bridge.RemoveMapFigure auf, dann state.MapFigures.Remove(id) und kehrt dann zurück
    # bridge-Ergebnis. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.

    # Ruft zuerst bridge.RemoveMapFigure auf, dann state.MapFigures.Remove(id) und gibt dann das Ergebnis bridge zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.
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
        UO.Print(UO.RemoveFigure(id))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ruft zuerst bridge.RemoveMapFigure auf, dann state.MapFigures.Remove(id) und gibt dann das Ergebnis bridge zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Löscht eine lokale Kartenfigur anhand ihres ID.
#
# Integer – das Ergebnis von bridge.RemoveMapFigure: 1/0 basierend auf der Anwesenheit einer entfernten Figur. Runtime-Datensatz
# wird unabhängig vom Ergebnis von bridge gelöscht.

Sub Main()
    # Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrien sind nicht vorhanden
    # verändern sich.

    # Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrie ändern sich nicht.
    Dim id = 1
    Dim first = UO.RemoveFigure(id)
    Dim second = UO.RemoveFigure(id)
    UO.Print(STR(first) & " " & STR(second))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrie ändern sich nicht.

---

[ru](API-UO-RemoveFigure) · [en](API-UO-RemoveFigure-en) · [uk](API-UO-RemoveFigure-uk) · [de](API-UO-RemoveFigure-de) · [fr](API-UO-RemoveFigure-fr) · [it](API-UO-RemoveFigure-it) · [es](API-UO-RemoveFigure-es) · [zh-tw](API-UO-RemoveFigure-zh-tw) · [ja](API-UO-RemoveFigure-ja) · [ko](API-UO-RemoveFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

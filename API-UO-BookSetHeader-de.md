# UO.BookSetHeader

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Setzt Titel und Autor des geöffneten bearbeitbaren Buchs.

## Genaue Syntax

```text
UO.BookSetHeader(Title:Any, Author:Any) -> Unit
```

## Parameter

- `Title` — Titel: Befehl und Editor behalten die ersten 47 Zeichen.
- `Author` — Autor: Die ersten 29 Zeichen bleiben erhalten.

## Rückgabewert

Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine Serverbestätigung. Der Server kann sie ablehnen.

## Verhalten

- Zuerst das gewünschte Buch im Spiel öffnen. Verwendet wird das zuletzt geöffnete Buch, ohne ID-Argument. Bei mehreren Büchern die Auswahl prüfen. Get liest geladene Daten und fordert fehlende Seiten nicht an.
- Der Manager speichert Bücher auch ohne Grafik im Sitzungszustand. Schließen und Öffnen der Spielansicht erhält Buch und Entwurf. Schließen des Buchs selbst entfernt es; eine Trennung löscht Serverbücher.
- Nur bearbeitbare Bücher erlauben Änderungen. Ungültige Seiten und zu langer Text werden abgelehnt. BookSetText prüft alle Seiten vor dem Senden und schreibt bei einem späteren Fehler nicht teilweise.

### Interne Funktionen: vom Aufruf zum Ergebnis

Der Server liefert Kopf, Seitenzahl und Inhalt. SessionBooks prüft vollständige Pakete, speichert Daten und aktualisiert die Ansicht. Basic wählt über die Bridge das letzte Buch; SessionBook liest Zeilen oder prüft und sendet Änderungen. ModernBookGump zeigt dieselben Daten und erhält Entwürfe beim Trennen der Grafik.

#### 1. GetOpenBook

Zuerst das gewünschte Buch im Spiel öffnen. Verwendet wird das zuletzt geöffnete Buch, ohne ID-Argument. Bei mehreren Büchern die Auswahl prüfen. Get liest geladene Daten und fordert fehlende Seiten nicht an.

Der Manager speichert Bücher auch ohne Grafik im Sitzungszustand. Schließen und Öffnen der Spielansicht erhält Buch und Entwurf. Schließen des Buchs selbst entfernt es; eine Trennung löscht Serverbücher.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetOpenBook`.

#### 2. ReceiveHeader

Nur bearbeitbare Bücher erlauben Änderungen. Ungültige Seiten und zu langer Text werden abgelehnt. BookSetText prüft alle Seiten vor dem Senden und schreibt bei einem späteren Fehler nicht teilweise.

Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine Serverbestätigung. Der Server kann sie ablehnen.

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; Funktion `ReceiveHeader`.

Die Hilfsfunktion ist vollständig. Ihr TRUE bestätigt nur lokale Prüfung und Aufruf, keine Speicherung auf dem Server.


## Beispiele

### Direkter Aufruf

```vb
# Direkter Aufruf
#
# Setzt Titel und Autor des geöffneten bearbeitbaren Buchs.
#
# Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine
# Serverbestätigung. Der Server kann sie ablehnen.

SUB Main()
    # Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen
    # bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind
    # Beispiele.

    UO.BookSetHeader("Mining route", "Alice")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind Beispiele.

### Praktisches Beispiel

```vb
# Praktisches Beispiel
#
# Setzt Titel und Autor des geöffneten bearbeitbaren Buchs.
#
# Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine
# Serverbestätigung. Der Server kann sie ablehnen.

SUB Main()
    # Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen
    # bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind
    # Beispiele.

    VAR route = "Northern mine"
    VAR author = "Alice"
    UO.BookSetHeader("Route: " + route, author)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind Beispiele.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Setzt Titel und Autor des geöffneten bearbeitbaren Buchs.
#
# Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine
# Serverbestätigung. Der Server kann sie ablehnen.

SUB Main()
    # Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen
    # bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind
    # Beispiele.
    # Die Hilfsfunktion ist vollständig. Ihr TRUE bestätigt nur lokale Prüfung und Aufruf, keine
    # Speicherung auf dem Server.

    VAR requested = SetNotebookHeader("Supply list", "Alice")
END SUB

FUNCTION SetNotebookHeader(title, author)
    IF Len(title) > 47 OR Len(author) > 29 THEN
        RETURN FALSE
    END IF
    UO.BookSetHeader(title, author)
    RETURN TRUE
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind Beispiele.
- Die Hilfsfunktion ist vollständig. Ihr TRUE bestätigt nur lokale Prüfung und Aufruf, keine Speicherung auf dem Server.

---

[ru](API-UO-BookSetHeader) · [en](API-UO-BookSetHeader-en) · [uk](API-UO-BookSetHeader-uk) · [de](API-UO-BookSetHeader-de) · [fr](API-UO-BookSetHeader-fr) · [it](API-UO-BookSetHeader-it) · [es](API-UO-BookSetHeader-es) · [zh-tw](API-UO-BookSetHeader-zh-tw) · [ja](API-UO-BookSetHeader-ja) · [ko](API-UO-BookSetHeader-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

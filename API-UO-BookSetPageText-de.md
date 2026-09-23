# UO.BookSetPageText

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Books](UO-Topic-books)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ersetzt eine Seite des geöffneten bearbeitbaren Buchs.

## Genaue Syntax

```text
UO.BookSetPageText(Page:Any, Text:Any) -> Unit
```

## Parameter

- `Page` — Seitennummer ab 1, keine Buch-ID. Die Seitenzahl kommt vom Server.
- `Text` — Text: Chr(10) trennt Zeilen; Chr(13) wird entfernt. Höchstens 10 Zeilen pro Seite und 53 Zeichen pro Zeile; kein NUL.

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

#### 2. SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*

Nur bearbeitbare Bücher erlauben Änderungen. Ungültige Seiten und zu langer Text werden abgelehnt. BookSetText prüft alle Seiten vor dem Senden und schreibt bei einem späteren Fehler nicht teilweise.

Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine Serverbestätigung. Der Server kann sie ablehnen.

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; Funktion `SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*`.

Die Hilfsfunktion ist vollständig. Ihr TRUE bestätigt nur lokale Prüfung und Aufruf, keine Speicherung auf dem Server.


## Beispiele

### Direkter Aufruf

```vb
# Direkter Aufruf
#
# Ersetzt eine Seite des geöffneten bearbeitbaren Buchs.
#
# Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine
# Serverbestätigung. Der Server kann sie ablehnen.

SUB Main()
    # Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen
    # bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind
    # Beispiele.

    UO.BookSetPageText(2, "Camp A")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind Beispiele.

### Praktisches Beispiel

```vb
# Praktisches Beispiel
#
# Ersetzt eine Seite des geöffneten bearbeitbaren Buchs.
#
# Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine
# Serverbestätigung. Der Server kann sie ablehnen.

SUB Main()
    # Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen
    # bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind
    # Beispiele.

    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind Beispiele.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Ersetzt eine Seite des geöffneten bearbeitbaren Buchs.
#
# Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine
# Serverbestätigung. Der Server kann sie ablehnen.

SUB Main()
    # Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen
    # bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind
    # Beispiele.
    # Die Hilfsfunktion ist vollständig. Ihr TRUE bestätigt nur lokale Prüfung und Aufruf, keine
    # Speicherung auf dem Server.

    VAR requested = AppendNote(1, "Return before night")
END SUB

FUNCTION AppendNote(page, line)
    IF Len(line) > 53 THEN
        RETURN FALSE
    END IF
    VAR previous = UO.BookGetPageText(page)
    IF previous = "" THEN
        UO.BookSetPageText(page, line)
        RETURN TRUE
    END IF
    VAR lineCount = 1
    FOR VAR index = 1 TO Len(previous)
        IF Mid(previous, index, 1) = Chr(10) THEN
            lineCount = lineCount + 1
        END IF
    NEXT
    IF lineCount >= 10 THEN
        RETURN FALSE
    END IF
    UO.BookSetPageText(page, previous + Chr(10) + line)
    RETURN TRUE
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind Beispiele.
- Die Hilfsfunktion ist vollständig. Ihr TRUE bestätigt nur lokale Prüfung und Aufruf, keine Speicherung auf dem Server.

[Русский](API-UO-BookSetPageText) · [English](API-UO-BookSetPageText-en) · [Українська](API-UO-BookSetPageText-uk) · [Deutsch](API-UO-BookSetPageText-de) · [Français](API-UO-BookSetPageText-fr) · [Italiano](API-UO-BookSetPageText-it) · [Español](API-UO-BookSetPageText-es) · [繁體中文](API-UO-BookSetPageText-zh-tw) · [日本語](API-UO-BookSetPageText-ja) · [한국어](API-UO-BookSetPageText-ko)

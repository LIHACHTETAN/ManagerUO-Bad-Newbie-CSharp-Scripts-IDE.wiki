# UO.BookSetText

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Books](UO-Topic-books)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schreibt Text ab Seite eins des geöffneten bearbeitbaren Buchs.

## Genaue Syntax

```text
UO.BookSetText(Text:Any) -> Unit
```

## Parameter

- `Text` — Text: Chr(10) trennt Zeilen; Chr(13) wird entfernt. Höchstens 10 Zeilen pro Seite und 53 Zeichen pro Zeile; kein NUL.

## Rückgabewert

Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine Serverbestätigung. Der Server kann sie ablehnen.

## Verhalten

- Zuerst das gewünschte Buch im Spiel öffnen. Verwendet wird das zuletzt geöffnete Buch, ohne ID-Argument. Bei mehreren Büchern die Auswahl prüfen. Get liest geladene Daten und fordert fehlende Seiten nicht an.
- Der Manager speichert Bücher auch ohne Grafik im Sitzungszustand. Schließen und Öffnen der Spielansicht erhält Buch und Entwurf. Schließen des Buchs selbst entfernt es; eine Trennung löscht Serverbücher.
- Nur bearbeitbare Bücher erlauben Änderungen. Ungültige Seiten und zu langer Text werden abgelehnt. BookSetText prüft alle Seiten vor dem Senden und schreibt bei einem späteren Fehler nicht teilweise.
- BookSetText trennt Seiten mit Chr(12), sonst nach je 10 Zeilen. Übrige alte Seiten bleiben; für vollständigen Ersatz vorher ausdrücklich BookClearText aufrufen. Leerer Text ersetzt nur Seite eins.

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

Zuerst das gewünschte Buch im Spiel öffnen. Verwendet wird das zuletzt geöffnete Buch, ohne ID-Argument. Bei mehreren Büchern die Auswahl prüfen. Get liest geladene Daten und fordert fehlende Seiten nicht an.


## Beispiele

### Direkter Aufruf

```vb
# Direkter Aufruf
#
# Schreibt Text ab Seite eins des geöffneten bearbeitbaren Buchs.
#
# Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine
# Serverbestätigung. Der Server kann sie ablehnen.

SUB Main()
    # Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen
    # bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind
    # Beispiele.

    UO.BookSetText("Mining route" + Chr(10) + "Start at camp")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind Beispiele.

### Praktisches Beispiel

```vb
# Praktisches Beispiel
#
# Schreibt Text ab Seite eins des geöffneten bearbeitbaren Buchs.
#
# Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine
# Serverbestätigung. Der Server kann sie ablehnen.

SUB Main()
    # Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen
    # bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind
    # Beispiele.

    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind Beispiele.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Schreibt Text ab Seite eins des geöffneten bearbeitbaren Buchs.
#
# Unit: kein Rückgabewert. Dies fordert eine Änderung an, liefert weder TRUE/FALSE noch eine
# Serverbestätigung. Der Server kann sie ablehnen.

SUB Main()
    # Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen
    # bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind
    # Beispiele.

    WriteRoute("Northern mine", "Bring bandages")
END SUB

SUB WriteRoute(destination, supplies)
    VAR firstPage = "Destination" + Chr(10) + destination
    VAR secondPage = "Supplies" + Chr(10) + supplies
    UO.BookSetText(firstPage + Chr(12) + secondPage)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gewünschte Buch muss offen sein, die benötigten Seiten geladen und für Änderungen bearbeitbar. 1, 2 und 3 sind Seitennummern; ihre Existenz prüfen. Namen und Text sind Beispiele.

[Русский](API-UO-BookSetText) · [English](API-UO-BookSetText-en) · [Українська](API-UO-BookSetText-uk) · [Deutsch](API-UO-BookSetText-de) · [Français](API-UO-BookSetText-fr) · [Italiano](API-UO-BookSetText-it) · [Español](API-UO-BookSetText-es) · [繁體中文](API-UO-BookSetText-zh-tw) · [日本語](API-UO-BookSetText-ja) · [한국어](API-UO-BookSetText-ko)

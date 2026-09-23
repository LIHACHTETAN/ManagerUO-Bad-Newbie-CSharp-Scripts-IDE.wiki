# UO.GetProfile

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Commands](Runtime-API-Alphabetical-Index)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die öffentliche Charakterbeschreibung des serverseitigen Profile-Fensters für Notizen/Textsuche, nicht das Manager-Konfigurationsprofil.

## Genaue Syntax

```text
UO.GetProfile(serial:Any) -> String
```

## Parameter

- `serial` — Charakter-Serial als Zahl, 0x-String oder "self"/"lasttarget". Kein Körpertyp, Dateiname oder Managerprofil.

## Rückgabewert

String: Textkörper ohne Kopf/Fuß. Leer ist gültig und auch das Ergebnis nach 3 Sekunden ohne Antwort. Kein Boolean. Jeder Aufruf sendet eine Anfrage; vorhandener Text einschließlich Fensterentwurf kommt sofort zurück, ohne Frischegarantie.

## Verhalten

- Text und Entwurf bleiben beim Grafikschließen in der Sitzung, ohne Veröffentlichung. Öffnen stellt Profile wieder her. Ausdrückliches Schließen des eigenen Profile sendet geänderten Text einmal; fremde Texte nie. Neue Serverantwort ersetzt Daten, Trennung löscht sie. GetProfile bearbeitet nichts.

### Interne Funktionen: vom Aufruf zum Ergebnis

SessionCharacterPanels prüft vollständige Pakete und speichert Datensätze im Sitzungsthread. Die Bridge liest ohne Grafik. GetProfile sendet 0xB8 und wartet bis 3 Sekunden in 25-ms-Schritten. Track ändert einen separaten Marker. ProfileGump/QuestArrowGump zeigen diese Daten. Pfeile zählen nicht zu GetGumpsCount.

#### 1. GetProfile

Liest die öffentliche Charakterbeschreibung des serverseitigen Profile-Fensters für Notizen/Textsuche, nicht das Manager-Konfigurationsprofil.

String: Textkörper ohne Kopf/Fuß. Leer ist gültig und auch das Ergebnis nach 3 Sekunden ohne Antwort. Kein Boolean. Jeder Aufruf sendet eine Anfrage; vorhandener Text einschließlich Fensterentwurf kommt sofort zurück, ohne Frischegarantie.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetProfile`.

#### 2. SessionCharacterPanels

Text und Entwurf bleiben beim Grafikschließen in der Sitzung, ohne Veröffentlichung. Öffnen stellt Profile wieder her. Ausdrückliches Schließen des eigenen Profile sendet geänderten Text einmal; fremde Texte nie. Neue Serverantwort ersetzt Daten, Trennung löscht sie. GetProfile bearbeitet nichts.

SessionCharacterPanels prüft vollständige Pakete und speichert Datensätze im Sitzungsthread. Die Bridge liest ohne Grafik. GetProfile sendet 0xB8 und wartet bis 3 Sekunden in 25-ms-Schritten. Track ändert einen separaten Marker. ProfileGump/QuestArrowGump zeigen diese Daten. Pfeile zählen nicht zu GetGumpsCount.

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; Funktion `SessionCharacterPanels`.

String: Textkörper ohne Kopf/Fuß. Leer ist gültig und auch das Ergebnis nach 3 Sekunden ohne Antwort. Kein Boolean. Jeder Aufruf sendet eine Anfrage; vorhandener Text einschließlich Fensterentwurf kommt sofort zurück, ohne Frischegarantie.


## Beispiele

### Direkte Anwendung

```vb
# Direkte Anwendung
#
# Liest die öffentliche Charakterbeschreibung des serverseitigen Profile-Fensters für
# Notizen/Textsuche, nicht das Manager-Konfigurationsprofil.
#
# String: Textkörper ohne Kopf/Fuß. Leer ist gültig und auch das Ergebnis nach 3 Sekunden ohne
# Antwort. Kein Boolean. Jeder Aufruf sendet eine Anfrage; vorhandener Text einschließlich
# Fensterentwurf kommt sofort zurück, ohne Frischegarantie.

SUB Main()
    # "self" liest den eigenen öffentlichen Text, keine Einstellungen; Antwort oder gespeicherter
    # Text.

    VAR note = UO.GetProfile("self")
    IF note <> "" THEN
        UO.Print(note)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- "self" liest den eigenen öffentlichen Text, keine Einstellungen; Antwort oder gespeicherter Text.

### Bedingung im Spiel

```vb
# Bedingung im Spiel
#
# Liest die öffentliche Charakterbeschreibung des serverseitigen Profile-Fensters für
# Notizen/Textsuche, nicht das Manager-Konfigurationsprofil.
#
# String: Textkörper ohne Kopf/Fuß. Leer ist gültig und auch das Ergebnis nach 3 Sekunden ohne
# Antwort. Kein Boolean. Jeder Aufruf sendet eine Anfrage; vorhandener Text einschließlich
# Fensterentwurf kommt sofort zurück, ohne Frischegarantie.

SUB Main()
    # Prüft lasttarget und das groß-/kleinschreibungsabhängige Wort "Healer". AddObject speichert
    # die ID als healerNote. Freitext beweist keinen NPC-Beruf.

    IF NOT UO.Exists("lasttarget") THEN
        RETURN
    END IF
    VAR note = UO.GetProfile("lasttarget")
    IF InStr(note, "Healer") > 0 THEN
        UO.AddObject("healerNote", "lasttarget")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Prüft lasttarget und das groß-/kleinschreibungsabhängige Wort "Healer". AddObject speichert die ID als healerNote. Freitext beweist keinen NPC-Beruf.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest die öffentliche Charakterbeschreibung des serverseitigen Profile-Fensters für
# Notizen/Textsuche, nicht das Manager-Konfigurationsprofil.
#
# String: Textkörper ohne Kopf/Fuß. Leer ist gültig und auch das Ergebnis nach 3 Sekunden ohne
# Antwort. Kein Boolean. Jeder Aufruf sendet eine Anfrage; vorhandener Text einschließlich
# Fensterentwurf kommt sofort zurück, ohne Frischegarantie.

SUB Main()
    # HasPublicNote prüft Existenz und Teiltext, liefert true/false. "Guild" ist Beispieltext; leer
    # beweist keine fehlende Servernotiz.

    IF HasPublicNote("lasttarget", "Guild") THEN
        UO.AddObject("guildNote", "lasttarget")
    END IF
END SUB

FUNCTION HasPublicNote(serial, phrase)
    IF NOT UO.Exists(serial) THEN
        RETURN FALSE
    END IF
    RETURN InStr(UO.GetProfile(serial), phrase) > 0
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- HasPublicNote prüft Existenz und Teiltext, liefert true/false. "Guild" ist Beispieltext; leer beweist keine fehlende Servernotiz.

[Русский](API-UO-GetProfile) · [English](API-UO-GetProfile-en) · [Українська](API-UO-GetProfile-uk) · [Deutsch](API-UO-GetProfile-de) · [Français](API-UO-GetProfile-fr) · [Italiano](API-UO-GetProfile-it) · [Español](API-UO-GetProfile-es) · [繁體中文](API-UO-GetProfile-zh-tw) · [日本語](API-UO-GetProfile-ja) · [한국어](API-UO-GetProfile-ko)

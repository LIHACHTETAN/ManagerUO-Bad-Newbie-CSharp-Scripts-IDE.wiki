# ClassicUO — Deutsche Anleitung

<!-- LOCALIZED-NAVIGATION:START -->
## Schnellstart

- [Startseite](Manual-DE)
- [Über das Projekt](Manual-DE)
- [Installation](DE-Installation)
- [Editionen und Paketinhalt](Manual-DE)
- [Sprachen](Languages)

## ClassicUO / Bad Newbie

- [Funktionen von Bad Newbie](DE-Bad-Newbie)
- [Schriftarten und Farben](DE-Bad-Newbie)
- [Hover Cards und Info Bar](DE-Bad-Newbie)
- [Zaubern und Bewegung](DE-Bad-Newbie)
- [Lokalisierung](DE-Bad-Newbie)
- [Einstellungen und Profile](DE-Bad-Newbie)

## Age of Power

- [Weltübersicht](DE-Age-of-Power)
- [Konsolenbefehle](DE-Age-of-Power-Console-Commands)
- [Quests und NPCs](DE-Age-of-Power-Quests)
- [Handwerk — Übersicht](DE-Age-of-Power-Crafting)
- [Gegenstandskatalog: Ressourcen, Fertigkeiten und Werkzeuge](DE-Item-Guide-Age-of-Power)
- [Ressourcen und Beschaffung](DE-Age-of-Power-Resources)

## Yoko Injection

- [Runtime](DE-Yoko)
- [Yoko IDE](DE-Yoko)
- [Skript-Schnellstart](DE-Yoko)
- [AutoLoad und Makros](DE-AutoLoad)
- [API-Handbuch und Inspector](DE-API-Manual)
- [Vollständige Runtime API](Runtime-API-Manual)
- [Alphabetischer API-Index](Runtime-API-Alphabetical-Index)
- [Runtime-API-Audit](Runtime-API-Audit)

## Entwicklung und Veröffentlichung

- [Architektur](DE-Build-and-Testing)
- [Aus Quellcode erstellen](DE-Build-and-Testing)
- [Tests](DE-Build-and-Testing)
- [Fehlerbehebung](DE-Troubleshooting)
- [FAQ](DE-Troubleshooting)
- [Sicherheit und Regeln](DE-Troubleshooting)
- [Datei-Upload-Reihenfolge](DE-Build-and-Testing)
- [Wiki veröffentlichen](DE-Build-and-Testing)
<!-- LOCALIZED-NAVIGATION:END -->

![ClassicUO Age of Power — Kyiv, Krieger und ukrainische Symbolik](images/wiki-hero-kyiv-warrior.png)

## Ausführliche deutsche Wiki

1. [Installation und Aktualisierung](DE-Installation)
2. [Bad-Newbie-Funktionen](DE-Bad-Newbie)
3. [Age-of-Power-Übersicht](DE-Age-of-Power)
4. [Server-Konsolenbefehle](DE-Age-of-Power-Console-Commands)
5. [Quests](DE-Age-of-Power-Quests)
6. [Handwerk](DE-Age-of-Power-Crafting)
7. [Ressourcen](DE-Age-of-Power-Resources)
8. [Yoko Runtime und IDE](DE-Yoko)
9. [AutoLoad und Makros](DE-AutoLoad)
10. [API Manual und Inspector](DE-API-Manual)
11. [Build und Tests](DE-Build-and-Testing)
12. [Fehlerbehebung](DE-Troubleshooting)

## Über diese Edition

**ClassicUO — Bad Newbie & Yoko Injection Edition** ist eine inoffizielle Windows-x64-Version mit ClassicUO, Bad-Newbie-Einstellungen, Yoko Injection Runtime, einem separaten Eclipse-Theia-IDE-Fenster und einem aus der tatsächlichen Runtime-Registrierung erzeugten API Manual.

Ultima-Online-Spieldaten sind nicht enthalten. Das Projekt ist kein offizielles Produkt von Electronic Arts, Broadsword, Ultima Online oder dem ClassicUO-Team.

## Paketinhalt

- `client` — fertiger Full-Client mit Yoko;
- `project` — Quellcode der vollständigen Edition;
- `client-without-yoko` — fertiger Bad-Newbie-Client ohne Yoko;
- `project-without-yoko` — Quellcode ohne Yoko;
- `open-font-pack` — optionale Schriften mit offenen Lizenzen;
- `verification` — Build- und Testberichte.

## Installation

1. Entpacken Sie das Release-Archiv in einen beschreibbaren Ordner.
2. Wählen Sie `client` oder `client-without-yoko`.
3. Starten Sie `ClassicUO.exe`.
4. Wählen Sie Ihren legal bezogenen Ultima-Online-Datenordner.
5. Konfigurieren Sie Server und Konto.

Vergleichen Sie den SHA-256-Wert des Archivs mit der benachbarten Datei `.sha256.txt`.

## Bad Newbie

Öffnen Sie **Options → Bad Newbie**. Verfügbar sind:

- Sichtweite und Gebietslinie;
- Hindernisumgehung mit bis zu fünf zusätzlichen Feldern;
- getrennte Zauberindikatoren für den eigenen Charakter, andere Spieler und NPC/Monster;
- Balkenlänge `0–200` Pixel, wobei `0` den Balken ausblendet;
- eigene Schrift, Größe und Farbe für Oberfläche, Journal, Chat, Overhead-Text, Namen, Schaden, Tooltips, Hover-Karten und Zauberbeschriftungen;
- eigene `.ttf`- und `.otf`-Dateien im Ordner `Fonts`;
- Hover-Karten für Charaktere, Gegenstände, Backpack, verschachtelte Behälter, Ausrüstung und Tiles;
- Info Bar, AutoLoot, AutoBuy und AutoSell.

Mit **Use original game/source color** bleibt der dynamische UO-Hue beim Schriftwechsel erhalten; der Text wird nicht schwarz.

Hover-Karten zeigen nur tatsächlich verfügbare Daten: Servername, lokale Beschriftung, serial, graphic/body/tile ID, hue, Menge, Koordinaten, Container, layer und empfangene Eigenschaften. Verborgene Serverwerte werden nicht erfunden.

## Yoko Runtime

Der Einstiegspunkt in Yoko BASIC lautet:

```vb
SUB Main()
    UO.Print('Yoko gestartet')
END SUB
```

Beim Öffnen oder Ändern wird das gesamte Dokument indiziert. Scrollen bis zum Dateiende ist nicht nötig. Mehrere Skripte können parallel mit unabhängigen Zuständen laufen.

Verwenden Sie in langen Schleifen `UO.Wait(...)`, damit die Oberfläche reagieren kann.

## Yoko IDE

Die IDE verwendet **Eclipse Theia** mit Monaco. Enthalten sind Explorer, Editor, Outline, Problems, Output, Debug Console, API Inspector, Variables, Watch, Call Stack und API Manual.

Statusfarben: Grün — läuft, Gelb — pausiert, Schwarz/normale Themenfarbe — ausgewählt und gestoppt.

| Aktion | Taste |
| --- | --- |
| Aktuelles Skript starten | `F5` |
| `SUB Main` ohne Debugging starten | `Ctrl+F5` |
| Debugging starten | `F4` |
| Validieren | `F6` |
| Pause/Fortsetzen | `F7` |
| Continue | `F8` |
| Breakpoint umschalten | `F9` |
| Step Over | `F10` |
| Step Into | `F11` |
| Step Out | `Shift+F11` |
| Stop | `Shift+F5` |
| Debugging neu starten | `Ctrl+Shift+F5` |
| API-Dokumentation zum Symbol | `Ctrl+F1` |

Schrittbefehle funktionieren, wenn der Debugger an einer Anweisung angehalten hat. Die aktuelle Zeile wird hervorgehoben.

## AutoLoad und Makros

AutoLoad-Dateien liegen direkt in `Autoload`; normale Skripte in `Autoload\Scripts`. Unterstützt werden `.sc`, `.inj`, `.bas` und `.txt`.

Die aktive Datei wird unter **Options → Yoko Injection** gewählt und für jeden Charakter getrennt gespeichert. Beim Betreten der Spielszene startet nur `SUB Main()` der gewählten Datei.

Unter **Options → Macros → Classic**:

- **Yoko Auto Load** listet Prozeduren der gewählten AutoLoad-Datei und bindet sie an Tasten;
- **Yoko Example** speichert ein vollständiges Skript `SUB Main() ... END SUB` im normalen Makroprofil.

Neue unbenannte IDE-Dateien werden in `Autoload\Scripts` gespeichert; geöffnete Dateien bleiben an ihrem ursprünglichen Pfad.

## API Manual

Nur die Runtime-Registrierung ist maßgeblich. Das Manual enthält echte Signaturen, Parameter, Standardwerte, Rückgabe/Wirkung, erlaubte Werte, Datenroute und gültige Yoko-Beispiele. Benutzerdefinierte `SUB` und `FUNCTION` erscheinen nur in Outline.

API-Audit: 0 fehlende, nicht registrierte, ungültige oder doppelte Einträge und 0 ungültige Beispiele.

## Fehlerbehebung

- Leeres API Manual: Full-Client prüfen und keine alten IDE-Dateien darüberkopieren.
- `Already running: Main`: aktive Instanz vor dem Neustart stoppen.
- F10/F11 deaktiviert: Debugging starten und an einem Breakpoint anhalten.
- Client reagiert nicht: `UO.Wait(...)` in Schleifen ergänzen.
- Kein NPC-Indikator: NPC/Monster-Schalter, Länge, Sichtweite und Serverereignisse prüfen.

Prüfen Sie vor der Automatisierung die Regeln Ihres Servers. Veröffentlichen Sie keine Zugangsdaten, privaten Profile, Logs oder geschützten Spieldaten.

---

<!-- LOCALIZED-NAVIGATION:START -->
**Navigation:**
- [Handbuch](Manual-DE)
- [Installation](DE-Installation)
- [Bad Newbie](DE-Bad-Newbie)
- [Yoko Runtime und IDE](DE-Yoko)
- [AutoLoad und Makros](DE-AutoLoad)
- [API-Handbuch](DE-API-Manual)
- [Vollständige Runtime API](Runtime-API-Manual)
- [Build und Tests](DE-Build-and-Testing)
- [Fehlerbehebung](DE-Troubleshooting)
- [Sprachen](Languages)

**Age of Power:**
- [Übersicht](DE-Age-of-Power)
- [Serverbefehle](DE-Age-of-Power-Console-Commands)
- [Quests](DE-Age-of-Power-Quests)
- [Handwerk](DE-Age-of-Power-Crafting)
- [Ressourcen](DE-Age-of-Power-Resources)
- [Gegenstandskatalog](DE-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

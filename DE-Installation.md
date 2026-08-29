# Installation — Deutsch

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

## Voraussetzungen

- Windows x64;
- ein entpacktes Release-Paket in einem Ordner mit Schreibrechten;
- legal bezogene Ultima-Online-Spieldaten;
- Adresse und Port des gewünschten Spielservers.

Der fertige Client ist als NativeAOT-Anwendung gebaut. Für den normalen Start des fertigen Clients muss kein .NET SDK installiert werden.

## Edition auswählen

Das Paket enthält zwei getrennte Clients:

| Ordner | Inhalt |
| --- | --- |
| `client` | Bad Newbie, Yoko Injection Runtime, Yoko IDE, API Manual, AutoLoad und Yoko-Makros |
| `client-without-yoko` | Bad Newbie ohne Yoko Runtime, IDE und Yoko-Makros |

Die entsprechenden Quellcodeordner heißen `project` und `project-without-yoko`. Mischen Sie keine Dateien der beiden Editionen.

## Fertigen Client installieren

1. Entpacken Sie das gesamte Archiv in einen neuen Ordner.
2. Öffnen Sie `client` oder `client-without-yoko`.
3. Starten Sie `ClassicUO.exe` aus diesem Ordner.
4. Geben Sie bei der ersten Einrichtung den Ordner der Ultima-Online-Spieldaten an.
5. Konfigurieren Sie Server, Port und Konto wie gewohnt.
6. Prüfen Sie nach dem Login, ob der richtige Charakter und das richtige Profil geladen wurden.

Starten Sie `ClassicUO.exe` nicht ohne die danebenliegenden Bibliotheken und Ressourcen. Kopieren Sie außerdem keine einzelnen ausführbaren Dateien über eine ältere Installation.

## Integrität des Downloads prüfen

Wenn neben dem Archiv eine Datei `.sha256.txt` veröffentlicht wurde, vergleichen Sie die Prüfsumme:

```powershell
Get-FileHash .\ClassicUO-BadNewbie-YokoInjection.zip -Algorithm SHA256
```

Der angezeigte Wert muss mit der veröffentlichten Prüfsumme übereinstimmen.

## Erster Start der Full-Edition

1. Öffnen Sie **Options → Yoko Injection**.
2. Wählen Sie den AutoLoad für den aktuellen Charakter.
3. Drücken Sie **Apply**.
4. Öffnen Sie Yoko IDE.
5. Erstellen oder öffnen Sie eine Skriptdatei.
6. Stellen Sie sicher, dass eine vollständige `SUB Main()` vorhanden ist.
7. Starten Sie sie über **Run Script** oder `F5`.

Neue unbenannte Dateien speichert die IDE standardmäßig in `Autoload\Scripts`. Eine bereits geöffnete Datei wird wieder an ihren ursprünglichen Pfad geschrieben.

## Eigene Schriften installieren

Kopieren Sie `.ttf`- oder `.otf`-Dateien in `Fonts` neben dem Client. Ist der Client bereits geöffnet, verwenden Sie **Reload Fonts folder** und danach **Apply**. Die Schriften werden nur vom Client geladen und nicht systemweit in Windows installiert.

## Sicher aktualisieren

Sichern Sie vor einem Austausch mindestens:

- Profile und Einstellungen;
- eigene AutoLoad-Dateien;
- `Autoload\Scripts`;
- eigene Dateien aus `Fonts`.

Entpacken Sie eine neue Ausgabe in einen leeren Ordner und übernehmen Sie nur Ihre Daten. Alte Runtime-, IDE- oder Rendering-Bibliotheken können bereits behobene Fehler zurückbringen.

## Kurze Funktionskontrolle

- Der Login-Bildschirm erscheint und der Client findet die Spieldaten.
- **Options → Bad Newbie** lässt sich öffnen und **Apply** behält Änderungen.
- In der Full-Edition öffnen sich Yoko IDE und API Manual.
- Ein minimales Skript mit `UO.Print(...)` startet und beendet sich.
- Die Without-Yoko-Edition zeigt keine Yoko-Seite und keine Yoko-Makros.

[Weiter: Bad Newbie](DE-Bad-Newbie)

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

[Українська](Settings-and-Profiles) · [Русский](RU-Settings-and-Profiles) · [English](EN-Settings-and-Profiles) · [Deutsch](DE-Settings-and-Profiles) · [Français](FR-Settings-and-Profiles) · [Italiano](IT-Settings-and-Profiles) · [Español](ES-Settings-and-Profiles) · [繁體中文](ZH-TW-Settings-and-Profiles) · [日本語](JA-Settings-and-Profiles) · [한국어](KO-Settings-and-Profiles)

# Einstellungen und Profile


## Sparbereich

Einige Parameter sind für die Installation global, andere werden im Charakterprofil gespeichert.

### Charakterprofil

- ausgewählte AutoLoad-Datei;
- lokale Signaturen von Objekten;
- die meisten Einstellungen der Spieloberfläche;
- Layout und Parameter eines bestimmten Charakters.

### Globale Einstellungen

- Grenzwert FPS und zugehörige allgemeine Installationsparameter;
- Einstellungen, die beim Profilwechsel gespeichert werden sollen.

## Anwenden

Auf den Einstellungsseiten sollte **Anwenden**:

1. Lesen Sie den aktuellen Status von Feldern und Kontrollkästchen.
2. Einstellungen auf den aktiven Client anwenden;
3. Notieren Sie sie im richtigen Profilbereich.
4. Setzen Sie die Kontrollkästchen beim erneuten Öffnen der Seite nicht zurück.

## Wichtige Korrekturen

- Experimentelle Flags werden nach „Anwenden“ gespeichert.
- FPS kehrt nach dem Neustart nicht spontan zu 60 zurück;
- Durch das Deaktivieren von Click Automove wird eine bereits geplante Fortsetzung gestoppt.
- Durch das Deaktivieren der standardmäßigen UO-Hotkeys werden benutzerdefinierte Zuweisungen nicht gelöscht.
- Auto Open Doors verwendet eine bestimmte serial-Tür und begrenzt wiederholte Anfragen.

## Sicherung

Kopieren Sie vor dem Update das Einstellungsverzeichnis und Ihre eigenen Skripte. Veröffentlichen Sie Ihr Profil nicht, ohne es zu löschen: Es kann Charakternamen, Serveradresse, Pfade und benutzerdefinierte Makros enthalten.

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [API](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes)

<!-- MANAGER-PORTABLE -->
<a name="manager-data"></a>
## Manager: Löschen und lokale Daten

Profilkarte auswählen und Profil löschen wählen; für Gruppen die Gruppe auswählen und Löschen wählen. Die Bestätigung nennt den Eintrag. Eine Gruppe wird mit ihren Profilen gelöscht; Skriptdateien bleiben erhalten.

Aktive Profilsitzungen zuerst beenden. Manager verhindert das Löschen laufender Profile oder ihrer Gruppe. Abbrechen erhält die Daten.

Der Standardordner Game Manager neben Manager enthält Profile, Einstellungen, Layouts, WebView2-Daten und neue Zugangsdaten. Credentials speichert mit Windows DPAPI verschlüsselte Passwörter. Ein anderer Windows-Benutzer oder Computer erfordert erneute Eingabe. Frühere Windows Credential Manager-Einträge bleiben bis zum Ersetzen lesbar.

[Befehlsmodi und Offline-IDE](DE-Command-Modes-and-Offline-IDE)

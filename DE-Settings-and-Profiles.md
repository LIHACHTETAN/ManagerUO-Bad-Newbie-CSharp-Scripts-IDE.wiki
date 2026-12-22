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

## FPS und saubere Bilder

Das über Manager geöffnete Spielfenster verwendet die gewählte FPS-Grenze ohne zusätzliche Pause nach jedem Bild. Stellen Sie die FPS in den Clientoptionen ein und drücken Sie Apply. Die FPS-Reduzierung bei inaktivem Fenster ist eine eigene Option. Der gewählte Wert ist eine Obergrenze; die tatsächliche Leistung hängt von Szene, Computer und Grafiktreiber ab.

Die Farb-, Tiefen- und Schablonenpuffer der Welt werden vor jedem Bild gelöscht. Dadurch bleiben nach Kamerabewegungen keine alten Schatten oder Bildspuren in freigelegten Bereichen zurück. Das Schließen des Spielfensters erhält Sitzung und laufende Skripte.

## Offline-Skripte und gespeicherter Startsatz

Manager speichert die Skriptliste jedes Profils in `Game Manager/ScriptWorkspaces`, auch wenn sie leer ist. Laden fügt die Datei zur Liste hinzu. Start führt das vorbereitete Skript aus. [Mit einer Manager-Sitzung arbeiten](DE-Session-Workflow)

Satz speichern sichert die aktuelle Liste, Reihenfolge und Autostart-Optionen für die nächste Anmeldung. Laden oder Entladen allein verändert den gespeicherten Satz nicht und löscht keine Datei. Speichern von Code startet ein laufendes Skript nicht neu; der nächste Start oder Reload liest die gespeicherte Datei.

## Gruppen und gemeinsame Sitzung

Wählen Sie eine Gruppe und verbinden oder trennen Sie ihre Profile mit den zugehörigen Schaltflächen. Ein aktives Profil erhält keine zweite Sitzung. Trennen beendet die Gruppensitzungen; das Schließen nur des Spielfensters lässt Sitzung und Skripte weiterlaufen. Manager öffnet dieselbe IDE und API Manual auch für Client ohne integrierte IDE. Bereiche lassen sich ablösen, skalieren und wiederherstellen.

## Karte, Entfernung und Bewegungslimit

Die Karte bereitet das vollständige Bild der aktuellen Weltkarte vor und zeigt den Ladefortschritt. Das erste Lesen benötigt Zeit; anschließend erlaubt der Cache Verschieben ohne erneutes Laden jedes Gebiets. Das Mausrad zoomt um den Zeiger. Zielentfernung und Bewegungslimit stehen im Kartenfenster bereit; Fertigkeitsaktionen sind dort nicht enthalten.

`UO.LimitMove(2000)` begrenzt die Entfernung vom Start zum Ziel nach der Formel `max(abs(targetX-startX), abs(targetY-startY))`. Die Route selbst kann länger sein. `UO.LimitMove(0)` hebt diese Begrenzung auf. Aus einem Skript gilt der eingestellte Grenzwert für Koordinatenbewegung, `Follow` und Pfadabfragen im aktuellen Lauf. Beide Karten verwenden den gespeicherten Sitzungswert. Ein eigenständiger Chatbefehl kann ihn ändern. Ausdrücklich angegebene Grenzen und Zeitlimits einzelner Aufrufe gelten weiterhin. [UO.LimitMove](DE-API-UO-LimitMove)

## Ping und Fehlermeldungen

Ping nennt die Messmethode: Spielantwort, ICMP oder TCP. Vergleichen Sie Werte derselben Methode. Eine direkte Manager-Verbindung gilt nicht als Proxy; echte Proxy-Routen werden nicht umgangen. Manager kann Server- oder Netzwerklatenz nicht beseitigen. Fehlermeldungen enthalten Ursache und mögliche Abhilfe in der gewählten Sprache; technische Compilerdiagnosen bleiben erhalten.
<!-- MANAGER-COPY-CONTROLS -->

## Profile und Gruppen kopieren

Die Schaltfläche + neben Gruppen erstellt eine Gruppe. Das Menü ⋯ bietet neue Profile, das Verbinden und Trennen der gesamten ausgewählten Gruppe sowie Umbenennen, Kopieren und Löschen. Das Menü ⋯ der Charakterkarte kopiert oder löscht das Profil.

Eine Profilkopie übernimmt Verbindungs- und Proxy-Einstellungen, Module sowie Pfade, Reihenfolge und Autostart des gespeicherten Skriptsatzes. Eine Gruppenkopie enthält alle Mitglieder. Neue Kennungen und Passwortdatensätze sind vom Original unabhängig; ein fester lokaler Port wird automatisch gewählt. Kopien bleiben getrennt. Skriptdateien werden weiterhin über dieselben gespeicherten Pfade verwendet und nicht dupliziert. Das Löschen einer Kopie entfernt weder das Original noch Skriptdateien.
<!-- MANAGER-SEVEN-SETTINGS -->

## Manager-Einstellungen

Oberflächensprache · Design · Client · Lokaler Dienst · Editor · Skripte · Tastenkürzel · Sicherungen · Bedienfelder · Updates

Verbindungs- und Clienteinstellungen werden für jedes Profil getrennt gespeichert.

Dieselbe C# IDE und API Manual wie im grafischen Client. Geöffnete Fenster teilen eine Sitzung; Editor und Handbuch sind auch offline verfügbar.

Dateien, Reihenfolge und Autostart des ausgewählten Profils.

Manager-Tastenkürzel gelten außerhalb von Eingabefeldern und offenen Dialogen. Editor-Tastenkürzel werden in der C# IDE eingestellt.

| Tastenkürzel | Module |
| --- | --- |
| `Ctrl + Shift + M` | Karte |
| `Ctrl + Shift + I` | C# IDE |
| `Ctrl + Shift + A` | API Manual |
| `Ctrl + Shift + J` | Gemeinsames Journal |
| `Ctrl + Shift + P` | Profileinstellungen |
| `Ctrl + Shift + O` | Manager-Einstellungen |

### Sicherungen

Zum Sichern Manager und alle Spielsitzungen schließen, dann den gesamten Ordner Game Manager kopieren. Zum Wiederherstellen Programme schließen und den Inhalt der Sicherung in diesen Ordner zurückkopieren.

Gespeicherte Passwörter sind verschlüsselt und nur unter demselben Windows-Konto wiederherstellbar. API-Schlüssel und externe KI-Einstellungen werden getrennt gespeichert.

Vor der ersten Sicherung die Passwörter im neuen Manager erneut speichern. Spieldateien und Skripte außerhalb des Einstellungsordners getrennt sichern.
<!-- EXECUTION-OWNERSHIP -->

## Ausführungszustand und Spieleinstellungen

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Das grafische Kontrollkästchen C# IDE steuert den Editor und nicht die Engine-Ausführung. Die ausdrückliche Modulfreigabe einer Manager-Sitzung ist davon getrennt.

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

<!-- MANAGER-WORKFLOW-REV10 -->

## ManagerUO-Updates

Aktivieren Sie unter „Manager-Einstellungen → Updates“ die Prüfung beim Start. Schalten Sie zusätzlich die automatische Installation ein, wenn ManagerUO verfügbare Updates herunterladen und installieren soll. „Jetzt prüfen“ startet eine manuelle Prüfung. Für ein prüfbares Updatepaket steht die Installation zur Verfügung. ManagerUO vergleicht Version, Revision und Veröffentlichungsdatum des GitHub-Releases.

Speichern Sie vor der Installation geänderte Profile. ManagerUO zeigt Download und Paketprüfung an, beendet aktive Sitzungen und übergibt die Installation an einen separaten Prozess. Nach der Installation startet ManagerUO mit den gespeicherten Profilen und Einstellungen neu. Steht für ein Release kein passendes Paket bereit, zeigt ManagerUO dessen Version an.

## Grafischen Client separat starten

Starten Sie `ClassicUO.exe` ohne ManagerUO. Wählen Sie im Anmeldefenster ein ManagerUO-Profil aus einer Gruppe oder die manuelle Anmeldung mit Konto und Passwort. Beim Profilwechsel kann der Client neu starten, um Clientversion und Spieldateien zu laden. Ein verfügbares gespeichertes Profilpasswort liest der Client aus dem geschützten Speicher des aktuellen Windows-Benutzers.

Das zuletzt von ManagerUO im Spielfenster geöffnete Profil übergibt tatsächliche Serveradresse und Port, Clientversion, Verzeichnis der Spieldateien, Verschlüsselung und Wiederverbindungseinstellungen an `settings.json`. Das verwaltete Fenster nutzt das lokale Gateway seiner Sitzung. Der separate Start verwendet die Daten des Spielservers. Profilpasswörter bleiben im geschützten ManagerUO-Speicher.

[Sitzungsablauf in ManagerUO](DE-Session-Workflow)

[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager: Fenster, Protokolle und Karte

Manager und Full_Client teilen eine Spielsitzung. Das Schließen des Spielfensters beendet sie nicht. Fenster, ausgewählte Ansichten, Filter und Entwürfe werden in Game Manager gespeichert. Wiederhergestellte Entwürfe werden niemals automatisch gesendet.

Der Spielchat zeigt Servermeldungen, Sprache, Rufe, Gruppe, Gilde, Allianz, Flüstern, Emotes, Zauber, GM-Chat und globalen Chat. Die Kontrollkästchen bestimmen, welche Kategorien sichtbar sind. Im globalen Chat werden Kanal und Absender angezeigt.

Das Skriptprotokoll vereint Ausgabe, Debugging und Ausführungsfehler, einschließlich `UO.Print`, `UO.AddToSystemJournal` und `UO.AddToSystemJournalEx`. Es zeigt Ausgaben einer aktiven Skriptsitzung auch bei einem nicht verbundenen Charakter. Diagnosen für unvollständigen Code erscheinen in IDE Problems.

Im Nachrichtenfeld von Manager leiten `/`, `\` und `|` den Text an Gruppe, Gilde und Allianz. Beispielsweise sendet `/2 Hallo` eine private Nachricht an das zweite Gruppenmitglied. Der ausgewählte Charakter muss zum Senden im Spiel sein.

Legen Sie die Zahl der letzten Zeilen je Protokoll fest, etwa 50 oder 100. Neue Zeilen verdrängen die ältesten. 0 deaktiviert die zusätzliche Kürzung; die Schutzgrenze beträgt 2000 Zeilen pro Charakter. Die Ansicht aller Charaktere zeigt ebenfalls die letzten N Zeilen, während deren Verläufe getrennt bleiben. Einstellungen überleben Neustarts; kein Befehl zum Löschen des Spieljournals wird gesendet.

Die Manager-Karte zeigt nur den neuesten Todesort pro Charakter. Der nächste Tod ersetzt den vorherigen Ort. Profil- und Ebenenwechsel sowie Neustarts stellen alte Markierungen nicht wieder her.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [UO API](DE-UO-API-by-Topic)

<a name="manager-bad-newbie-defaults"></a>
## Bad-Newbie-Bereich: unabhängige Einstellungen

Der Bad-Newbie-Bereich ist in Seitenleiste und Arbeitsbereich des Managers verfügbar und lässt sich in ein eigenes Fenster verschieben. Das gewählte Profil hat 22 unabhängige Einstellungen, darunter ViewRange, AutoCloseDoors und IgnoreStaminaCheck. Bearbeiten und Speichern funktionieren auch offline oder bei deaktiviertem Modul.

Dies sind Engine-Standardwerte für künftige Ausführungen, getrennt vom grafischen Client-Profile. Laufende Skripte behalten ihre Werte. Der Status zeigt sofortige oder spätere Anwendung an. Revisionen und Fensteraktualisierungen schützen neuere Daten sowie Daten anderer Profile vor veralteten Fenstern.

Portable Datei: `Game Manager/BadNewbie/<profileGuidN>.json`. Beim Start überschreibt nur eine vorhandene gespeicherte Datei die Standardwerte; ohne Datei bleiben die eigenen Engine-Standardwerte. Siehe [Ausführungseinstellungen](DE-Script-Gameplay-Settings).

[Українська](UO-API-by-Topic) · [Русский](RU-UO-API-by-Topic) · [English](EN-UO-API-by-Topic) · [Deutsch](DE-UO-API-by-Topic) · [Français](FR-UO-API-by-Topic) · [Italiano](IT-UO-API-by-Topic) · [Español](ES-UO-API-by-Topic) · [繁體中文](ZH-TW-UO-API-by-Topic) · [日本語](JA-UO-API-by-Topic) · [한국어](KO-UO-API-by-Topic)

# UO API nach Thema

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Wählen Sie ein Thema passend zu Ihrer Aufgabe. Die Seite eines Befehls enthält Parameter, Rückgabewert und Beispiele.

[Engine-Aufrufe und interne Funktionen](DE-Runtime-Call-Flow)

[Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use)

<!-- UO-TOPIC-NAV -->

- [Figuren, Ausrüstung und Kreaturen](#uo-task-character)
- [Gegenstände, Behälter und Handel](#uo-task-items)
- [Bewegung, Karten und Spielwelt](#uo-task-movement)
- [Zielauswahl, Kampf und Magie](#uo-task-targeting)
- [Kommunikation und Journal](#uo-task-journal)
- [Benutzeroberfläche und Steuerung](#uo-task-client-ui)
- [Sitzungen, Profile und Skripte](#uo-task-client-connection)
- [Daten, Integrationen und Diagnose](#uo-task-http)

<a name="uo-task-character"></a>

## Figuren, Ausrüstung und Kreaturen

| Abschnitt | Ziel |
| --- | --- |
| [Zeichen](DE-UO-Topic-character) | Der Zustand Ihres Charakters, Ihrer Eigenschaften, Widerstände und Ihrer Ausrüstung. Verwenden Sie für eine bestimmte Entität eine Überladung mit serial, wenn sie sich auf der Befehlskarte befindet. [UO.Equipt](DE-UO-Topic-character#uo-equipt-integer). |
| [Charaktere und Kreaturen](DE-UO-Topic-mobiles) | Charaktere, NPC, Monster und Haustiere, die dem Kunden bereits bekannt sind. Serial definiert eine bestimmte Kreatur, body/type ihre Grafiken; das sind unterschiedliche Bedeutungen. [UO.IsNPC](DE-UO-Topic-mobiles#uo-isnpc-explicit). |
| [Buffs & Effekte](DE-UO-Topic-buffs-effects) | Bedienfeld für Effekte und Statusprüfung. Eine negative Statusprüfung bedeutet nicht, dass alle möglichen Auswirkungen fehlen. |
| [Fähigkeiten](DE-UO-Topic-skills) | Anwenden von Fertigkeiten, Lesen von Werten und Verwalten von Fertigkeitssperren. Der Name des Skills und die Verfügbarkeit der Aktion hängen von den vom Client/Server unterstützten Daten ab. |

<a name="uo-task-items"></a>

## Gegenstände, Behälter und Handel

| Abschnitt | Ziel |
| --- | --- |
| [Gegenstände](DE-UO-Topic-items) | Eigenschaften, Nutzung und Überlassung von Gegenständen. Serial wählt einen bestimmten Artikel aus; type/graphic wählt die Ansicht aus. Die Übergabe der Stapeleinheiten und die Anzahl der überführten Artikel haben unterschiedliche Parameter. |
| [Container](DE-UO-Topic-containers) | Inhalt lesen, Zielcontainer öffnen und auswählen. Ein geschlossener oder noch nicht beladener Container liefert dem Kunden keine vollständige Liste der Artikel. |
| [Suchen](DE-UO-Topic-search) | Auswahl eines Suchbereichs und Filters, Bearbeitung des Ergebnisses, Liste der gefundenen Elemente und Ausnahmen. Überprüfen Sie den Wert „nicht gefunden“ auf der Befehlskarte: serial, Menge und Liste – unterschiedliche Ergebnisse. |
| [Geschäfte und Händler](DE-UO-Topic-shops-vendors) | Kauf, Verkauf, Store-Einträge, Verzögerungen und persönliche Händlerpreise. AllPrice und MassPriceMove verwenden das type des Elements, sofern in ihren Optionen angegeben. |
| [Handel](DE-UO-Topic-trade) | Fenster zum sicheren Austausch zwischen Spielern: Teilnehmer, Container, Status, Bestätigung und Stornierung. |

<a name="uo-task-movement"></a>

## Bewegung, Karten und Spielwelt

| Abschnitt | Ziel |
| --- | --- |
| [Bewegung](DE-UO-Topic-movement) | Charakterbewegung, Wegaufbau, Türen, Hindernisse und Schrittverzögerungen. Befehle zum Bewegen von Gegenständen befinden sich unter Gegenstände → Moving Gegenstände. [UO.LimitMove](DE-API-UO-LimitMove) — Reichweite der Bewegung. |
| [Welt & Geometrie](DE-UO-Topic-world-geometry) | Koordinaten, Entfernungen, Sichtlinie, Geländegängigkeit und Kartendaten. Das Abrufen einer Route wird separat in Bewegung beschrieben. |
| [Multis & Häuser](DE-UO-Topic-multis-houses) | Zusammengesetzte Objekte der Welt: Häuser und andere Multis, ihre Teile und Position auf der Karte. |
| [Boote](DE-UO-Topic-boats) | Kontrolle der Bewegung und des Anhaltens des Bootes; Die Teamverfügbarkeit wird durch das aktuelle Boot und den Server bestimmt. |

<a name="uo-task-targeting"></a>

## Zielauswahl, Kampf und Magie

| Abschnitt | Ziel |
| --- | --- |
| [Targeting](DE-UO-Topic-targeting) | Manuelle Reaktion mit Zielcursor und voreingestellter Reaktion WaitTarget. Das Festlegen eines erwarteten Ziels und das Ausführen einer Aktion sind separate Vorgänge. |
| [Kampf](DE-UO-Topic-combat) | Angriff, Kampfmodus, Waffenfähigkeiten und Verbandsheilung. Die Anfrage des Clients und die vom Server ausgeführte Aktion sind unterschiedlich. |
| [Magie](DE-UO-Topic-magic) | Zauber, Fähigkeiten und Bewegung mit Magie. Für gezieltes Handeln legen Sie vorab das Ziel fest und prüfen Sie die Einsatzbedingungen. |
| [Quests & Tugenden](DE-UO-Topic-quests-virtues) | Allgemeine Kundenanfragen zu Quests und Tugenden. Age of Power-Servermissionen werden in einem separaten Abschnitt des Wikis beschrieben. |

<a name="uo-task-journal"></a>

## Kommunikation und Journal

| Abschnitt | Ziel |
| --- | --- |
| [Journal](DE-UO-Topic-journal) | Suchen und warten Sie auf Nachrichten, Zeilenindizes, Zeit, Farbe und serial-Autor. Trennen Sie alte Protokollzeilen von der Meldung, die Sie nach der Aktion erwarten. |
| [Sprache & Chat](DE-UO-Topic-speech-chat) | Charaktersprache, Emotionen, Chatkanäle und Filter. Der lokale Nachrichtendruck im Client befindet sich im Client UI. |
| [Gruppe](DE-UO-Topic-party) | Gruppeneinladungen, Mitglieder, Austritt und Nachrichten. Diese Transaktionen unterscheiden sich von der allgemeinen Rede und dem kommerziellen Austausch. |
| [Bücher](DE-UO-Topic-books) | Spielbücher lesen und bearbeiten: Titel, Seiten und Text. Die gültigen Seitenzahlen und den Aufnahmeeffekt finden Sie auf der Karte. |

<a name="uo-task-client-ui"></a>

## Benutzeroberfläche und Steuerung

| Abschnitt | Ziel |
| --- | --- |
| [Client UI](DE-UO-Topic-client-ui) | Meldungen anzeigen, Fenster warten, Objekte anzeigen und IDE öffnen. Diese Schritte ersetzen nicht das Senden von Sprache an den Server. |
| [Gump-Fenster](DE-UO-Topic-gumps) | Serverfenster lesen und Antworten senden: Schaltflächen, Kontrollkästchen, Optionsfelder und Felder. Das Fenster ID, der Eigentümer serial und der Index des geöffneten Fensters sind nicht austauschbar. |
| [Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus) | Alte Menüs, Kontextmenüs und Texteingabe. Dies sind separate Mechanismen; Entnehmen Sie die Artikelnummer aus der Antwort des gewünschten Menüs. |
| [Maus & Tastatur](DE-UO-Topic-mouse-keyboard) | Maus- und Tastatureingabe. Bildschirmkoordinaten, Weltzellen und Koordinaten innerhalb eines Gumps haben unterschiedliche Bedeutungen. |
| [Sound & visuelle Umgebung](DE-UO-Topic-sound-visual-environment) | Geräusche, Beleuchtung, Jahreszeit und Kundenwettereffekte. |

<a name="uo-task-client-connection"></a>

## Sitzungen, Profile und Skripte

| Abschnitt | Ziel |
| --- | --- |
| [Client & Verbindung](DE-UO-Topic-client-connection) | Verbindung, Welteintragsstatus, Latenz, Serveradresse und Charakterliste. |
| [Proxy](DE-UO-Topic-proxy) | Kompatible Namen API für Proxys. Das bloße Vorhandensein eines Namens im Register beweist noch nicht die Berechtigung für den Transport: Die tatsächlichen Einschränkungen sind in jeder Karte angegeben. |
| [Profile & Konfiguration](DE-UO-Topic-profiles-configuration) | Profile, Speichereinstellungen, globale Werte und Hotkeys. Der globale Laufzeitwert und die lokale Prozedurvariable haben unterschiedliche Lebensdauern. [UO.GetGlobalShared](DE-API-UO-GetGlobalShared) · [UO.SetGlobalShared](DE-API-UO-SetGlobalShared). |
| [Skripte & Laufzeit](DE-UO-Topic-scripts-runtime) | Starten, Anhalten, Stoppen von Skripten und Prozeduren, Instanzinformationen, Ereignissen und Warten. Terminate und StopScript arbeiten auf unterschiedlichen Ausführungsebenen. |
| [Aufnahme/Wiedergabe](DE-UO-Topic-record-playback) | Unterstützte Aktionen aufzeichnen und wiederholen. Die Zusammensetzung der Aufnahme- und Wiedergabebeschränkungen wird durch die Implementierung der Befehle bestimmt. |

<a name="uo-task-http"></a>

## Daten, Integrationen und Diagnose

| Abschnitt | Ziel |
| --- | --- |
| [HTTP](DE-UO-Topic-http) | HTTP-Abfragen und Lesen der Antwort. Der Statuscode, der Header und der Antworttext sind separate Daten. [UO.Messenger](DE-UO-Topic-http#uo-messenger) – Textnachrichten auf Telegram, Discord und Viber. |
| [Dateien/JSON/Daten](DE-UO-Topic-files-json-data) | Dateien, JSON-, C#-Arrays und -Sammlungen sowie kompatible UO-Helfer. Integrierte Funktionen C# werden ohne UO geschrieben. |
| [Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility) | Konvertiert Zahlen, serial und ältere Skriptformate. Ein kompatibler Name kann Einschränkungen oder einen ausdrücklich verbotenen Vorgang aufweisen – dies ist auf der Karte angegeben. |
| [Lokalisierung](DE-UO-Topic-localization) | Abrufen lokalisierter Cliloc-Text- und Codierungsinformationen. Die Befehlsnamen API werden beim Wechsel der Sprache nicht übersetzt. |
| [Diagnose & Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection) | Inspektion von Objekten, Fliesen und Gumpen, Überprüfung von Namen, Parametern und Signaturen API. Das Vorhandensein einer Signatur bestätigt nicht die Möglichkeit einer Spielaktion im aktuellen Zustand. [Info / Hide / Mount / Global](DE-Information-and-Shared-Globals). |

<!-- EXECUTION-OWNERSHIP -->

## Ausführungszustand und Spieleinstellungen

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Das grafische Kontrollkästchen C# IDE steuert den Editor und nicht die Engine-Ausführung. Die ausdrückliche Modulfreigabe einer Manager-Sitzung ist davon getrennt.

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

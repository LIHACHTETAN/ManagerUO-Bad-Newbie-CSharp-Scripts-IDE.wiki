[Українська](Age-of-Power-Console-Commands) · [Русский](RU-Age-of-Power-Console-Commands) · [English](EN-Age-of-Power-Console-Commands) · [Deutsch](DE-Age-of-Power-Console-Commands) · [Français](FR-Age-of-Power-Console-Commands) · [Italiano](IT-Age-of-Power-Console-Commands) · [Español](ES-Age-of-Power-Console-Commands) · [繁體中文](ZH-TW-Age-of-Power-Console-Commands) · [日本語](JA-Age-of-Power-Console-Commands) · [한국어](KO-Age-of-Power-Console-Commands)

# Age of Power – Konsolenspielerteams

[Age of Power](DE-Age-of-Power) · [Quellen](DE-Age-of-Power-Sources)

[Was sind diese Befehle](#was-sind-das-für-befehle) · [Grundlegende Befehle](#grundlegende-befehle) · [Händler](#kaufleute) · [Allgemeine Befehle](#allgemeine-befehle) · [Kommunikation](#kommunikation) · [Handwerk](#handwerk) · [Charakter und Fertigkeiten](#charakter-und-fähigkeiten) · [Gefängnis und Statistiken](#gefängnis-und-statistiken) · [Tiermanagement](#tiermanagement) · [Hausverwaltung](#hausverwaltung) · [Schiffsverwaltung](#schiffskontrolle) · [Bankkonto](#bankkonto) · [Gilde](#gilde) · [Andere Befehle Zeichen](#andere-zeichenbefehle)


> Die Liste ist zum Kopieren normalisiert und beschreibt nicht die interne Implementierung des Servers.

## Was sind das für Befehle?

Befehle Age of Power sind Sätze, die der Charakter im Spiel sagt. ClassicUO sendet sie als reguläres Sprachpaket an den Server, und der Server entscheidet, ob es sich bei der Zeile um einen Befehl oder eine reguläre Sprache handelt. Sie sind nicht in Runtime API C# Scripts IDE enthalten und sollten nicht zum [Runtime API-Handbuch](DE-Runtime-API-Manual) hinzugefügt werden.

In der Originalliste wird das typografische Zeichen `‘` als Präfix verwendet. Zum Kopieren wird hier das übliche ASCII-Apostroph `'` verwendet.

### Manuelle Eingabe

Öffnen Sie die Spieleingabezeile, schreiben Sie den gesamten Befehl und drücken Sie `Enter`:

```text
'pc status
```


Verwenden Sie `UO.Say`, um sicherzustellen, dass die Zeile als Sprache an den Server gesendet wird:




## Grundlegende Befehle

| Befehl/Satz | Ziel |
| --- | --- |
| `bank` | In der Nähe des Bankiers öffnet er einen persönlichen Banksafe. |
| `guards` | In der Stadtwache ruft eine Wache gegen Mörder und Kriminelle auf. |

## Kaufleute

Ersetzen Sie `<имя>` durch den genauen Namen des NPC-Händlers.

| Befehl/Satz | Zweck und Bedingungen |
| --- | --- |
| `<имя> buy` | Öffnen Sie eine Liste der NPC-Produkte in der Nähe. |
| `<имя> sell` | Zeigen Sie Artikel von backpack an, die NPC zum Kauf bereit sind. |
| `<имя> balance` | Informieren Sie sich über die Finanzlage Ihres eigenen Händlers. |
| `<имя> gold` | Holen Sie sich verdientes Gold von Ihrem eigenen Händler. |
| `<имя> deed` | Entfernen Sie Ihren eigenen Händler. Der Bedarf an 40 000 Gold wird auf dem Bankkonto angegeben und die nicht verkauften Gegenstände werden zur Bank übertragen. |
| `'pc allprice` | Legen Sie einen Preis für alle Artikel in der Tasche fest. |

## Allgemeine Befehle

| Team | Ziel |
| --- | --- |
| `'time` | Aktuelle Uhrzeit anzeigen. |
| `'name` | Namen anzeigen. |
| `'where` | Zeigt die aktuellen Koordinaten des Charakters an. |
| `'changepack` | Haupt-backpack ändern; das neue backpack muss im aktuellen sein. |
| `'rstats <radius>` | Zeigen Sie die Anzahl der Dinge in einem bestimmten Radius an. |
| `'allnames` | Der Befehl ist in der Liste vorhanden, seine Beschreibung wird dort jedoch nicht angezeigt. |
| `'resend` | Bildschirm aktualisieren; In der Hilfe wird es bei Texturdarstellungsfehlern empfohlen. |

## Kommunikation

| Befehl/Präfix | Ziel |
| --- | --- |
| `! <текст>` | Schreien: schreien. Bereich – `SumStat / 10` Schritte. |
| `; <текст>` | Flüstern: Flüstern. Bereich – mehrere Schritte oder `SumStat / 100`. |
| `'asay <текст>` | Nachricht an alle Mitglieder verbündeter Gilden. |
| `'gsay <текст>` | Nachricht an Mitglieder deiner Gilde, die online sind. |
| `'rsay <текст>` | Eine Botschaft an Angehörige der eigenen Rasse; Hobbits, Elfen, Zwerge, Drow, Vampire und Orks werden aufgeführt. |

## Handwerk

| Team | Ziel |
| --- | --- |
| `'pc craft <число>` | Wiederholen Sie nach einem erfolgreichen Versuch die Produktion des ausgewählten Artikels so oft wie angegeben. |
| `'craftcreate 0` | Zerstöre geschaffene Dinge; In der Beschreibung wird dies als ressourcenschonender Modus beim Training definiert. |
| `'craftcreate 1` | Verlassen Sie die geschaffenen Dinge erneut. |
| `'pc craft pack` | Wählen Sie eine Tasche aus, um die erstellten Artikel aufzubewahren. Limit – 241 Artikel pro Tasche. |

## Charakter und Fähigkeiten

| Team | Ziel |
| --- | --- |
| `'pc heal self` | Gönnen Sie sich Bandagen. |
| `'pc heal lt` | Mit Endzielverbänden behandeln. |
| `'pc quaf <тип>` | Trinken Sie die angegebene Tranksorte. Verfügbare Typen: `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana`, `lsd`. Der Befehl wird genau als `quaf` eingegeben und die Art des Giftes wird als `posion` eingegeben. |
| `'pc follow start` | Wählen Sie ein Ziel, das Sie verfolgen möchten. ein wiederholter Anruf hört auf zu folgen. |
| `'pc recharge on` / `'pc recharge off` | Aktivieren oder deaktivieren Sie den Runen-Auflademodus für Mark. Die angegebene Chance beträgt 30%. |
| `'pc repeat on` / `'pc repeat off` | Aktivieren oder deaktivieren Sie die automatische Wiederholung der Ressourcenextraktion. |
| `'pc autoarm on` / `'pc autoarm off` | Aktivieren oder deaktivieren Sie das automatische Ausrüsten von Waffen nach `pc heal` und `pc quaf`. |
| `'pc mine <направление>` | Bauen Sie Erz in der ausgewählten Richtung relativ zum Charakter ab. Die Liste wird als `center\|n\|s\|e\|w\|ne\|se\|sw\|ne` geschrieben; Wiederholung `ne` bleibt erhalten, da Option `nw` nicht angegeben ist. |
| `'pc <skill>` | Verwenden Sie den vollständigen Namen des Skills oder die angegebene Abkürzung aus der folgenden Tabelle. |

### Fertigkeitsnamen und Abkürzungen

| Fähigkeit | Gültige Optionen |
| --- | --- |
| Anatomy | `ANATOMY`, `ANAT` |
| Animal Lore | `ANIMALLORE`, `ANLORE`, `ANL` |
| Animal Taming | `TAMING`, `TAME` |
| Arms Lore | `ARMSLORE`, `ARLORE`, `ARL` |
| Begging | `BEGGING`, `BEG` |
| Blacksmithing | `BLACKSMITHING`, `BLACKSMITH`, `BS` |
| Cartography | `CARTOGRAPHY`, `CT`, `CART` |
| Detecting Hidden | `DETECTINGHIDDEN`, `DETECTH`, `DH` |
| Enticement | `ENTICEMENT`, `ENT` |
| Evaluating Intelligence | `EVALUATINGINTEL`, `EVALINT`, `EI` |
| Forensic Evaluation | `FORENSICS`, `FR` |
| Hiding | `HIDING`, `HIDE` |
| Inscription | `INSCRIPTION`, `INSCRIPT`, `INSCR` |
| Artikelidentifikation | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Geschmackserkennung | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## Gefängnis und Statistiken

| Befehl/Satz | Ziel |
| --- | --- |
| `jail time left` | Zeigen Sie im Gefängnis die verbleibende Zeit in Sekunden an. |
| `i want to be weakened` | Verringern Sie Strength um eins in der Nähe des blauen Humanoiden NPC. **Wichtig:** Die Seite druckt die Option `weaked` und in der Beschreibung - `weakened`; Die genaue vom Server akzeptierte Version sollte im Spiel überprüft werden. |
| `i want to be slower` | Verringern Sie Dexterity um eins in der Nähe des entsprechenden NPC. |
| `i want to be stupid` | Verringern Sie Intelligence um eins in der Nähe des entsprechenden NPC. |
| `i want to lock my <str\|dex\|int>` | Blockieren Sie das Wachstum der ausgewählten Statistik. |
| `i want to unlock my <str\|dex\|int>` | Schalte das Wachstum des ausgewählten Wertes frei. |

Der Server verarbeitet möglicherweise mehrere Wiederholungen des Downgrade-Befehls mit Verzögerung. Wiederholen Sie es nicht blind: Es gibt eine Warnung, dass fünf Wiederholungen den Wert um fünf Einheiten reduzieren können.

## Tiermanagement

Ersetzen Sie `<имя>` durch den Namen Ihres Haustiers.

| Phrase | Ziel |
| --- | --- |
| `<имя> come` | Rufen Sie Ihr Haustier an. |
| `<имя> kill` | Befehlen Sie einen Angriff auf das ausgewählte Ziel. |
| `<имя> follow` | Befehl, dem Besitzer zu folgen. |
| `<имя> stop` | Stoppen Sie das Haustier. |
| `<имя> release` | Lass das Haustier frei. |
| `<имя> transfer` | Übertragen Sie Ihr Haustier über Target an einen anderen Besitzer. |

## Hausverwaltung

Sagen Sie Sätze in Ihrem Zuhause und wählen Sie das gewünschte Objekt aus der angezeigten Zielscheibe aus.

| Phrase | Ziel |
| --- | --- |
| `I wish to lock this down` | Sichern Sie den Gegenstand im Haus. |
| `I wish to secure this` | Machen Sie den Container nur dem Eigentümer und seinen Freunden zugänglich. |
| `I wish to release this` | Lösen oder sichern. |
| `I wish to remove this` | Löschen Sie den ausgewählten Gegenstand im Haus gemäß den Serverregeln. |

## Schiffskontrolle

| Phrase | Ziel |
| --- | --- |
| `Forward` | Fangen Sie an, vorwärts zu gehen. |
| `Backward` | Beginnen Sie mit der Rückwärtsbewegung. |
| `Turn left` | Biegen Sie links ab. |
| `Turn right` | Biegen Sie rechts ab. |
| `Turn around` | Um 180 Grad drehen. |
| `One left` | Eine Zelle nach links verschieben. |
| `One right` | Eine Zelle nach rechts verschieben. |
| `Drop anchor` | Anker werfen und anhalten. |
| `Raise anchor` | Heben Sie den Anker. |
| `Convert to deed` | Rollen Sie das Schiff zur Tat. |

## Bankkonto

Diese Teams arbeiten in der Nähe des Bankiers.

| Team | Zweck und Bedingungen |
| --- | --- |
| `'bank add` | Wählen Sie Gold und zahlen Sie es auf Ihr Bankkonto ein; Die angegebene Gebühr beträgt 1%. |
| `'bank withdraw` | Gold vom Konto abheben; Die angegebene Gebühr beträgt 4%. |
| `'bank balance` | Kontostand anzeigen. |
| `'bank bill <число>` | Erstellen Sie einen Scheck über den angegebenen Betrag; Der angegebene Preis beträgt 250 Gold. |

## Gilde

Teams arbeiten in der Nähe des Zunftsteins.

| Team | Zweck und Bedingungen |
| --- | --- |
| `'guild cloak 1` | Kaufen Sie einen normalen Gildenumhang; Der angegebene Preis beträgt 1 000 Gold, 50% – an die Staatskasse. |
| `'guild cloak 2` | Kaufen Sie einen Umhang mit `+5` physischer Verteidigung und `+5` für alle Magieresistenz; Der angegebene Preis beträgt 10 000 Gold, 50% – an die Staatskasse. |
| `'guild cloak 3` | Hat die gleichen Eigenschaften und den gleichen Preis wie Option 2. |
| `'guild cloak 4` | Kaufen Sie einen Umhang mit `+9` physischer Verteidigung und `+9` für alle Magieresistenz; Der angegebene Preis beträgt 100 000 Gold, 50% – an die Staatskasse. |
| `'guild cloak 5` | Hat die gleichen Eigenschaften und den gleichen Preis wie Option 2. |
| `'guild pay` | Gildesteuer zahlen. |
| `'guild pay 0` | Bezahlen Sie alle Schulden. |
| `'guild pay <число>` | Zahlen Sie den angegebenen Betrag. |
| `'guild balance` | Zeigen Sie den Zustand der Gildenkasse an. |

### Nur für Gildenmeister

| Team | Zweck und Bedingungen |
| --- | --- |
| `'guild tax` | Entfernen Sie die festgelegte Steuer von allen Teilnehmern. |
| `'guild tax <число>` | Legen Sie eine Steuer für alle Teilnehmer fest. |
| `'guild tax <число> <serial>` | Legen Sie eine Steuer für einen bestimmten Charakter fest. |
| `'guild showtax` | Schuldentabelle anzeigen. |
| `'guild withdraw <число>` | Geld per Scheck aus der Staatskasse abheben. Minimum - 1 000 Gold; Der Scheck kostet 250 Gold. |

## Andere Zeichenbefehle

| Team | Ziel |
| --- | --- |
| `'pc status` | Zeigen Sie Karma, Ruhm, Kills, Sättigung und Magieresistenz. |
| `'pc net` | Öffnen Sie eine Reihe von Einstellungen zum Anzeigen von Servernachrichten und -objekten. |
| `'pc net all on` / `'pc net all off` | Aktivieren oder deaktivieren Sie alle Systemmeldungen. |
| `'pc norrobe on` / `'pc norrobe off` | Aktivieren oder deaktivieren Sie die Auferstehung im Auferstehungsgewand. Die Schreibweise `norrobe` wurde ohne Korrektur beibehalten. |
| `'pc lock <пароль>` | Blockiere den Zugang eines Charakters zur Bank. Das Passwort kann nicht im Wiki/Skript veröffentlicht oder gespeichert werden. |
| `'pc unlock <пароль>` | Entsperren Sie den Zugang zur Bank. Das Passwort kann nicht im Wiki/Skript veröffentlicht oder gespeichert werden. |

Siehe auch: [Age of Power](DE-Age-of-Power), [Quests](DE-Age-of-Power-Quests), [Herstellung und Ressourcen](DE-Age-of-Power-Crafting), [Sicherheit und Regeln](DE-Security-and-Server-Rules).

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [API](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes)

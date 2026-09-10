# Age of Power — Konsolenbefehle für Spieler

<!-- LOCALIZED-NAVIGATION:START -->
**Navigation:**
- [Handbuch](Manual-DE)
- [Installation](DE-Installation)
- [Bad Newbie](DE-Bad-Newbie)
- [Basic Runtime und IDE](DE-Basic)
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

## Funktionsweise dieser Befehle

Age-of-Power-Befehle sind Sätze, die der Charakter im Spiel spricht. ClassicUO sendet sie als gewöhnliche Sprachpakete an den Server; der Server entscheidet, ob eine Zeichenfolge ein Befehl oder normale Sprache ist. Sie gehören nicht zur Basic IDE Runtime API und nicht in das [Basic-API-Handbuch](DE-API-Manual).

Verwende den gewöhnlichen ASCII-Apostroph `'` als Befehlspräfix, damit Befehle zuverlässig kopiert werden können.

### Manuelle Eingabe

Öffne die Eingabezeile im Spiel, gib den vollständigen Befehl ein und drücke `Enter`:

```text
'pc status
```

### Aufruf aus einem Basic-Skript

Verwende `UO.Say`, damit die Zeichenfolge als Sprache an den Server gesendet wird:

```basic
SUB Main()
    UO.Say("'pc status")
END SUB
```

Verwende für einen Serverbefehl nicht den lokalen Aufruf `UO.Exec(...)`; dieser ist für Basic-Runtime-Befehle bestimmt.

## Hauptbefehle

| Befehl oder Satz | Zweck |
| --- | --- |
| `bank` | Öffnet in der Nähe eines Bankiers das persönliche Bankschließfach des Charakters. |
| `guards` | Ruft in einer städtischen Guard Zone eine Wache gegen einen Murderer oder Criminal. |

## Händler

Ersetze `<name>` durch den genauen Namen des NPC-Händlers.

| Befehl oder Satz | Zweck und Bedingungen |
| --- | --- |
| `<name> buy` | Öffnet die Warenliste des nahen NPCs. |
| `<name> sell` | Zeigt Gegenstände im Backpack, die der NPC ankauft. |
| `<name> balance` | Zeigt den Kontostand des eigenen Händlers. |
| `<name> gold` | Nimmt das verdiente Gold vom eigenen Händler entgegen. |
| `<name> deed` | Entfernt den eigenen Händler; dafür sind 40 000 Gold auf dem Bankkonto erforderlich, nicht verkaufte Gegenstände werden in die Bank verschoben. |
| `'pc allprice` | Legt einen Preis für alle Waren im Beutel fest. |

## Allgemeine Befehle

| Befehl | Zweck |
| --- | --- |
| `'time` | Zeigt die aktuelle Uhrzeit. |
| `'name` | Zeigt den Namen. |
| `'where` | Zeigt die aktuellen Koordinaten des Charakters. |
| `'changepack` | Wechselt den Haupt-Backpack; der neue Backpack muss sich im aktuellen befinden. |
| `'rstats <radius>` | Zeigt die Anzahl der Gegenstände im angegebenen Radius. |
| `'allnames` | Beschreibung unbekannt. |
| `'resend` | Aktualisiert die Anzeige; hilfreich bei fehlerhaft dargestellten Texturen. |

## Kommunikation

| Befehl oder Präfix | Zweck |
| --- | --- |
| `! <text>` | Rufen. Reichweite: `SumStat / 10` Schritte. |
| `; <text>` | Flüstern. Reichweite: mehrere Schritte oder `SumStat / 100`. |
| `'asay <text>` | Sendet eine Nachricht an alle Mitglieder verbündeter Gilden. |
| `'gsay <text>` | Sendet eine Nachricht an die online befindlichen Mitglieder deiner Gilde. |
| `'rsay <text>` | Sendet eine Nachricht an Mitglieder deiner Rasse: Hobbits, Elfen, Zwerge, Drow, Vampire und Orks. |

## Herstellung

| Befehl | Zweck |
| --- | --- |
| `'pc craft <number>` | Wiederholt nach einem erfolgreichen Versuch die Herstellung des gewählten Gegenstands entsprechend oft. |
| `'craftcreate 0` | Zerstört hergestellte Gegenstände als ressourcensparenden Trainingsmodus. |
| `'craftcreate 1` | Behält hergestellte Gegenstände wieder. |
| `'pc craft pack` | Wählt den Beutel für hergestellte Gegenstände. Grenze: 241 Gegenstände pro Beutel. |

## Charakter und Fertigkeiten

| Befehl | Zweck |
| --- | --- |
| `'pc heal self` | Verwendet Bandagen auf den eigenen Charakter. |
| `'pc heal lt` | Verwendet Bandagen auf das letzte Ziel. |
| `'pc quaf <type>` | Trinkt den angegebenen Tranktyp: `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana` oder `lsd`. Akzeptierte Schreibweisen umfassen `quaf` und `posion`. |
| `'pc follow start` | Wählt ein Ziel zum Folgen; ein erneuter Aufruf beendet das Folgen. |
| `'pc recharge on` / `'pc recharge off` | Aktiviert oder deaktiviert das Aufladen von Runen während Mark. Chance: 30 %. |
| `'pc repeat on` / `'pc repeat off` | Aktiviert oder deaktiviert die automatische Wiederholung der Ressourcensammlung. |
| `'pc autoarm on` / `'pc autoarm off` | Aktiviert oder deaktiviert das automatische erneute Ausrüsten der Waffe nach `pc heal` und `pc quaf`. |
| `'pc mine <direction>` | Baut Erz in der gewählten Richtung relativ zum Charakter ab: `center\|n\|s\|e\|w\|ne\|se\|sw\|ne`. |
| `'pc <skill>` | Verwendet eine Fertigkeit über ihren vollständigen Namen oder eine Abkürzung aus der folgenden Tabelle. |

### Fertigkeitsnamen und Abkürzungen

| Fertigkeit | Akzeptierte Formen |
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
| Item Identification | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Taste Identification | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## Gefängnis und Attribute

| Befehl oder Satz | Zweck |
| --- | --- |
| `jail time left` | Zeigt im Gefängnis die verbleibende Haftzeit in Sekunden. |
| `i want to be weakened` | Senkt Strength in der Nähe eines blauen humanoiden NPCs um eins. |
| `i want to be slower` | Senkt Dexterity in der Nähe des passenden NPCs um eins. |
| `i want to be stupid` | Senkt Intelligence in der Nähe des passenden NPCs um eins. |
| `i want to lock my <str\|dex\|int>` | Sperrt das Wachstum des gewählten Attributs. |
| `i want to unlock my <str\|dex\|int>` | Entsperrt das Wachstum des gewählten Attributs. |

Der Server kann mehrere wiederholte Befehle zur Attributssenkung verzögert verarbeiten. Wiederhole sie nicht unbedacht: Fünf Wiederholungen können das Attribut um fünf Punkte senken.

## Haustiersteuerung

Ersetze `<name>` durch den Namen des Haustiers.

| Satz | Zweck |
| --- | --- |
| `<name> come` | Ruft das Haustier zu dir. |
| `<name> kill` | Befiehlt dem Haustier, das gewählte Ziel anzugreifen. |
| `<name> follow` | Befiehlt dem Haustier, seinem Besitzer zu folgen. |
| `<name> stop` | Stoppt das Haustier. |
| `<name> release` | Entlässt das Haustier. |
| `<name> transfer` | Überträgt das Haustier über den Zielcursor an einen anderen Besitzer. |

## Haussteuerung

Sprich diese Sätze im eigenen Haus und wähle das gewünschte Objekt mit dem erscheinenden Zielcursor.

| Satz | Zweck |
| --- | --- |
| `I wish to lock this down` | Fixiert einen Gegenstand im Haus. |
| `I wish to secure this` | Macht einen Behälter nur für Besitzer und Freunde zugänglich. |
| `I wish to release this` | Löst einen fixierten oder gesicherten Gegenstand. |
| `I wish to remove this` | Entfernt den gewählten Hausgegenstand nach den Serverregeln. |

## Schiffssteuerung

| Satz | Zweck |
| --- | --- |
| `Forward` | Startet die Vorwärtsfahrt. |
| `Backward` | Startet die Rückwärtsfahrt. |
| `Turn left` | Dreht nach links. |
| `Turn right` | Dreht nach rechts. |
| `Turn around` | Dreht das Schiff um 180 Grad. |
| `One left` | Bewegt sich ein Tile nach links. |
| `One right` | Bewegt sich ein Tile nach rechts. |
| `Drop anchor` | Wirft den Anker und stoppt das Schiff. |
| `Raise anchor` | Holt den Anker ein. |
| `Convert to deed` | Verwandelt das Schiff wieder in eine Deed. |

## Bankkonto

Diese Befehle funktionieren in der Nähe eines Bankiers.

| Befehl | Zweck und Bedingungen |
| --- | --- |
| `'bank add` | Wählt Gold aus und zahlt es auf das Bankkonto ein; die Gebühr beträgt 1 %. |
| `'bank withdraw` | Hebt Gold vom Konto ab; die Gebühr beträgt 4 %. |
| `'bank balance` | Zeigt den Kontostand. |
| `'bank bill <number>` | Erstellt einen Scheck über den angegebenen Betrag; die Kosten betragen 250 Gold. |

## Gilde

Diese Befehle funktionieren in der Nähe des Gildensteins.

| Befehl | Zweck und Bedingungen |
| --- | --- |
| `'guild cloak 1` | Kauft einen gewöhnlichen Gildenumhang; Preis: 1 000 Gold, davon 50 % für die Gildenkasse. |
| `'guild cloak 2` | Kauft einen Umhang mit `+5` physischer Verteidigung und `+5` auf alle Magieresistenzen; Preis: 10 000 Gold, davon 50 % für die Gildenkasse. |
| `'guild cloak 3` | Hat dieselben Eigenschaften und denselben Preis wie Variante 2. |
| `'guild cloak 4` | Kauft einen Umhang mit `+9` physischer Verteidigung und `+9` auf alle Magieresistenzen; Preis: 100 000 Gold, davon 50 % für die Gildenkasse. |
| `'guild cloak 5` | Hat dieselben Eigenschaften und denselben Preis wie Variante 2. |
| `'guild pay` | Zahlt die Gildensteuer. |
| `'guild pay 0` | Begleicht den gesamten offenen Betrag. |
| `'guild pay <number>` | Zahlt den angegebenen Betrag. |
| `'guild balance` | Zeigt den Stand der Gildenkasse. |

### Nur für den Guild Master

| Befehl | Zweck und Bedingungen |
| --- | --- |
| `'guild tax` | Zieht die eingestellte Steuer von allen Mitgliedern ein. |
| `'guild tax <number>` | Legt die Steuer für alle Mitglieder fest. |
| `'guild tax <number> <serial>` | Legt die Steuer für einen Charakter fest. |
| `'guild showtax` | Zeigt die Tabelle der offenen Beträge. |
| `'guild withdraw <number>` | Hebt Geld aus der Gildenkasse als Scheck ab. Minimum: 1 000 Gold; Scheckkosten: 250 Gold. |

## Weitere Charakterbefehle

| Befehl | Zweck |
| --- | --- |
| `'pc status` | Zeigt Karma, Ruhm, Kills, Sättigung und Magieresistenzen. |
| `'pc net` | Öffnet Einstellungen zur Anzeige von Servermeldungen und Objekten. |
| `'pc net all on` / `'pc net all off` | Aktiviert oder deaktiviert alle Systemmeldungen. |
| `'pc norrobe on` / `'pc norrobe off` | Aktiviert oder deaktiviert die Wiederbelebung in einer Resurrection Robe. Verwendete Schreibweise: `norrobe`. |
| `'pc lock <password>` | Sperrt den Bankzugang des Charakters. Gib das Passwort niemals in der Wiki oder in einem Skript an und speichere es dort nicht. |
| `'pc unlock <password>` | Entsperrt den Bankzugang. Gib das Passwort niemals in der Wiki oder in einem Skript an und speichere es dort nicht. |

Siehe auch: [Age of Power](DE-Age-of-Power), [Quests](DE-Age-of-Power-Quests), [Herstellung und Ressourcen](DE-Age-of-Power-Crafting), [Deutsches Handbuch](Manual-DE).

<!-- LOCALIZED-NAVIGATION:START -->
**Navigation:**
- [Handbuch](Manual-DE)
- [Installation](DE-Installation)
- [Bad Newbie](DE-Bad-Newbie)
- [Basic Runtime und IDE](DE-Basic)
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

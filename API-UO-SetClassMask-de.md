# UO.SetClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Erstellt oder ersetzt eine benutzerdefinierte Geräteklasse für classMask in UO.AttackNearest. Sie wählen einen Namen und graphic/type Dinge; Integrierte Berufsbezeichnungen sind nicht erforderlich.

## Genaue Syntax

```text
UO.SetClassMask(name:Any, required:Any) -> Integer
UO.SetClassMask(name:Any, required:Any, forbidden:Any) -> Integer
```

## Parameter

- `name` — Eine nicht leere Zeichenfolge mit Ihrem Namen, zum Beispiel "DTMH", „my_group", "archer_with_shield“. Die Groß-/Kleinschreibung spielt keine Rolle, Leerzeichen an den Rändern werden entfernt. | , ; verboten: Dies sind Prioritätstrennzeichen. any/all/-1 sind für die Deaktivierung des Filters reserviert.
- `required` — Ein type, ein flaches Array von Alternativen oder ein Array obligatorischer Gruppen. Jede Gruppe ist type oder ein flaches Array. Sie benötigen mindestens eine Sache aus jeder Gruppe; Leere erforderliche Gruppen sind nicht zulässig. Jeder type ist ein Integer/numerischer/hex-String 1..65534. Eine tiefere Verschachtelung als ein Array von Gruppen wird nicht akzeptiert. Dabei handelt es sich um graphic-Dinge, nicht um serial- und nicht um body-Charaktere.
- `forbidden` — Optionales type oder flaches Array unzulässiger Typen. Standardmäßig gibt es keine verbotenen Elemente; Ein leeres Array ist ebenfalls zulässig. Wenn ein solcher Gegenstand getragen wird, gilt die Regel nicht. Die gleichen Grenzen 1..65534; -1/any werden hier nicht akzeptiert. Es ist unmöglich, alle Alternativen zu einer Pflichtgruppe vollständig zu verbieten.

## Rückgabewert

Integer 1 – die Regel wurde überprüft und aufgezeichnet. Ein ungültiger Typ/Name/eine leere erforderliche Gruppe/Inkonsistenz verursacht einen Skriptfehler, der von TRY/CATCH abgefangen werden kann; Die bisherige Regel bleibt bestehen. Gibt weder serial noch gefundene Zeichen zurück und startet keinen Angriff.

## Verhalten

- Der Name ist eine individuelle Bezeichnung, kein Serverberuf. Sie können die Regel DTMH, my_group oder ein anderes Wort nennen. Die Engine bestimmt Fertigkeiten/Klassen auf dem Server nicht anhand des Charakternamens.
- In required bedeutet ein type oder flaches Array mindestens eine Sache aus der Liste. Eine Reihe von Gruppen bedeutet: Sie benötigen mindestens eine Sache aus JEDER Gruppe. Zum Beispiel erfordert [Leder, Stäbe] Leder UND einen Stab. Hierbei handelt es sich um eine Reihe von Alternativen und nicht um die Verpflichtung, die gesamte aufgeführte Garderobe zu tragen.
- Jeder ausgerüstete Gegenstand von forbidden schließt den Charakter von dieser Regel aus, auch wenn required abgeschlossen ist. Leder plus das verbotene chain erfüllt nicht die Lederregel. Andere Regeln werden weiterhin getestet.
- Berücksichtigt werden nur beladene Gegenstände, die auf den Schichten 1..24 getragen werden, mit Ausnahme des Rucksacks 21. Der Inhalt des Rucksacks/der Truhe, der Halterung 25, des Lagers 26..28 und der Bank 29 gilt nicht als Kleidung. Vergleicht graphic/type; serial, Name und hue-Dinge werden hier nicht verwendet.
- Ohne die entsprechende geladene Ausrüstung stimmt die Liste nicht überein. Das Fehlen eines verbotenen Elements in den lokalen Daten beweist nicht, dass es auf dem Server nicht vorhanden ist, sofern der Server das Gerät noch nicht gesendet hat. Der Client errät keine versteckten Daten.
- Die Regeln gehören zu einem runtime-Skript, einschließlich seiner Funktionen und Include; werden nicht auf andere unabhängige Starts übertragen und nicht im Profil gespeichert. Definieren Sie diese bei einem erneuten Start erneut, beispielsweise durch die allgemeine Einrichtungsprozedur. Wiederholtes SetClassMask ersetzt die Regel mit demselben Namen erst, nachdem die neuen Daten vollständig überprüft wurden.
- Arrays werden bei der Registrierung kopiert. Durch Ändern des ursprünglichen Arrays wird die Regel nicht geändert: SetClassMask wiederholen. Mehrere Übereinstimmungsregeln werden durch die Reihenfolge der Namen in classMask aufgelöst. Es gibt keine Standard-Bekleidungstische für Kellner.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ReadClassName

Überprüft den Namen und die reservierten Trennzeichen.

Kein Wörterbuch fester Berufe.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadClassName`.

#### 2. ReadEquipmentGroup

Überprüft Typen und erstellt separate Sätze graphic.

Skript-Arrays ändern die Regel nach dem Aufruf nicht.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadEquipmentGroup`.

#### 3. SetClassMask

Prüft auf Inkonsistenzen und ersetzt die Regel unter der Wörterbuchsperre atomar.

Gibt 1 zurück; Liegt ein Fehler vor, gibt es keinen Ersatz.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SetClassMask`.

Die Regeln werden in der InjectionApiUO-Instanz gespeichert, ohne Netzwerkpakete und ohne Aufzeichnung von Profileinstellungen.


## Beispiele

### DTMH: Ihr eigener Skin ohne chain

```vb
FUNCTION Gear(ParamArray values())
    # Gibt ein Array übergebener Werte zurück, ohne im Spiel zu suchen.
    RETURN values
END FUNCTION

SUB Main()
    VAR myLeather = Gear(0x13C4, 0x13C7)
    VAR forbiddenChain = Gear(0x13BF, 0x13C0)
    # Jeder aufgeführte Lederartikel; Kein einziger chain aus dem Verbot.
    UO.SetClassMask("DTMH", myLeather, forbiddenChain)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("leather_enemy", enemy)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- DTMH – nur Ihr Name. Werte in myLeather/forbiddenChain sind Beispiele: Ersetzen/ergänzen Sie durch echte graphic Ihres Servers. Eine flache Liste bedeutet OR, kein vollständiger Satz.

### Ihre Namen, Ihre Sachen und die Reihenfolge des Angriffs

```vb
FUNCTION Gear(ParamArray values())
    # Gibt ein Array übergebener Werte zurück, ohne im Spiel zu suchen.
    RETURN values
END FUNCTION

SUB Main()
    # Ungefähr graphic/type. Überprüfen Sie Ihre Artikel mit Info/GetType.
    # Die Liste enthält nur die von Ihnen zugelassenen Typen, es handelt sich hierbei nicht um serial-Elemente.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: ein Artikel von leather UND einer von staves; chain ist verboten.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # Jäger: ein Artikel von bows; Wir schränken andere Dinge nicht ein.
    UO.SetClassMask("охотник", bows)
    # schwer: mindestens ein gelistetes Plattending.
    UO.SetClassMask("тяжёлый", plate)

    VAR notoriety = "5|6"     # Enemy ODER Murderer.
    VAR distance = 12         # Bis zu den Zellen 12 einschließlich X/Y.
    VAR body = -1             # Jeder Körper, nicht nur human.
    VAR maxZ = 8              # Der Höhenunterschied beträgt nicht mehr als 8 Einheiten Z.
    VAR nearest = true        # Nächste INSIDE erste verfügbare Klasse.
    VAR color = -1            # Alle hue-Körper und -Kleidungsstücke von hue werden nicht gefiltert.
    VAR classMask = "DTMH|тяжёлый|охотник"
    VAR aliveOnly = true      # Wir sortieren die toten mobiles aus.
    VAR visibleOnly = true    # Für den Kunden sichtbar; das ist nicht CheckLOS.
    VAR enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)
    IF enemy = 0 THEN
        UO.Print("No matching enemy; no attack sent")
        RETURN
    END IF
    # AttackNearest hat das Ziel bereits an den Angriffshandler gesendet; der zweite Attack wird nicht benötigt.
    UO.AddObject("selected_enemy", enemy)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- DTMH wird zuerst ausgewählt; nur wenn es keine passenden DTMH gibt - schwer, dann Jäger. DTMH auf 10-Zellen hat Vorrang vor Heavy auf 2-Zellen. Um die Reihenfolge umzukehren, ändern Sie die Zeile classMask. Von den beiden DTMH wird der nächstgelegene ausgewählt.
- Gear ist eine vollständig reduzierte Benutzerfunktion BASIC, kein separater Befehl UO. Die beiden Arrays in Gear(leather, staves) bilden zwei erforderliche Gruppen. Die Hinzufügung des Typs zu leather erweitert die Alternativen; erfordert nicht das Tragen von zwei Lederartikeln.

### Vollständiger Satz erforderlicher Typen über DIM

```vb
SUB Main()
    # Zwei getrennte Gruppen: Sie müssen BEIDE aufgeführten Typen tragen.
    DIM required[1]
    DIM torso[0]
    DIM weapon[0]
    torso[0] = 0x13C4
    weapon[0] = 0x0DF0
    required[0] = torso
    required[1] = weapon
    UO.SetClassMask("мой_комплект", required)
    # Die Sachen im Rucksack sind nicht geeignet. Hue Dinge werden nicht berücksichtigt.
    VAR enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("outfit_enemy", enemy)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- DIM required[1] erstellt zwei Elemente mit den Indizes 0 und 1. Die beiden verschachtelten Gruppen erfordern torso UND weapon; flach [torsoType,weaponType] würde torso ODER weapon bedeuten.

### Vor dem nächsten Angriff grundsätzlich die Kleidung wechseln

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 0x13B2
    UO.SetClassMask("приоритетный", allowed)
    # Jetzt wollen wir nach einem anderen graphic suchen: Nur das Array zu ändern reicht nicht aus.
    allowed[0] = 0x0F50
    UO.SetClassMask("приоритетный", allowed)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("updated_outfit", enemy)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die erneute Registrierung ersetzt eine Kopie der Regel. Der alte Name bleibt derselbe, sodass die Prioritätszeile nicht neu geschrieben werden muss.

---

[ru](API-UO-SetClassMask) · [en](API-UO-SetClassMask-en) · [uk](API-UO-SetClassMask-uk) · [de](API-UO-SetClassMask-de) · [fr](API-UO-SetClassMask-fr) · [it](API-UO-SetClassMask-it) · [es](API-UO-SetClassMask-es) · [zh-tw](API-UO-SetClassMask-zh-tw) · [ja](API-UO-SetClassMask-ja) · [ko](API-UO-SetClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.AttackNearest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Wählt ein geeignetes Kampfziel aus und übergibt es an den Angriffsführer. Filter begrenzen die zulässigen Zeichen. benutzerdefiniert classMask legt Ausrüstung und Klassenpriorität fest, nearest – Auswahl innerhalb einer Klasse.

## Genaue Syntax

```text
UO.AttackNearest(notoriety:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any, visibleOnly:Any) -> Integer
```

## Parameter

- `notoriety` — Vom Server empfangener Zeichenbeziehungsstatus: 0 – unbekannt, 1 – Innocent, 2 – Ally, 3 – Gray, 4 – Criminal, 5 – Enemy, 6 – Murderer, 7 – Invulnerable. Die Zahl bedeutet einen Status; "5|6" oder ein Array von Zahlen – eine der oben genannten. Es liegt nicht an der Farbe der Kleidung oder der Klasse. Eine negative Zahl (normalerweise -1), 0xFFFF, "any", eine leere Zeichenfolge oder ein leeres Array deaktiviert diesen Filter separat. Eine ungültige Zeichenfolge ohne gültige Zahlen findet niemanden. Die Reihenfolge der Status legt keine Priorität fest. Der 5-Filter wählt Enemy aus und wählt nicht automatisch ein beliebiges NPC/Monster aus. Die tatsächlichen Werte hängen vom Server ab.
- `distance` — Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt die gleiche Zelle X/Y. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `body` — Graphic Körper des Charakters/NPC, nicht ID eines bestimmten Charakters und nicht type der getragenen Rüstung. Eine Zahl, eine hex-Zeichenfolge, eine "0x0190|0x0191"-Zeichenfolge oder ein Zahlenarray. 0x0190 (400) – menschlich männlich; 0x0191 (401) – weiblicher Mensch. Die Maske vereint beide Körper. Die Liste umfasst nicht automatisch andere Rassen, Geister oder Transformationen; [Tabelle der Normkörper](API-human). Eine negative Zahl (standardmäßig -1), 0xFFFF, "any", eine leere Zeichenfolge oder ein leeres Array separat – ein beliebiger Körper. Unbekannter Text ohne gültige Nummer führt zu einem leeren Ergebnis.
- `maxZ` — Maximales abs(Z Ziel – Z deines Charakters) inklusive, in Einheiten der Z Welt. Dabei handelt es sich nicht um die Anzahl der Stockwerke oder Zellen X/Y. maxZ=4 mit Z-Spieler. 10 ermöglicht Z-Ziele. 6..14; 0 erfordert genau die gleiche Höhe. Standardmäßig/für eine negative Zahl wird UO.FindVertical() verwendet. Auf der Treppe kann gleich Z das gewünschte Ziel eliminiert werden. Auch ein kleiner Unterschied Z beweist nicht die Zugänglichkeit des Bodens.
- `nearest` — true/1 verwendet standardmäßig das am besten übereinstimmende Zeichen. Der gleiche Abstand ist bei kleineren serial zulässig. false/0 speichert das erste geeignete Objekt in der Reihenfolge der Client-Liste, wählt nicht das am weitesten entfernte aus. Bei classMask gilt zuerst die Klassenpriorität, dann der Abstand innerhalb der Klasse.
- `color` — Hue von mobile selbst: Integer oder numerische/hex-Zeichenfolge. Negative Zahl (standardmäßig -1) und 0xFFFF – beliebig hue; 0 ist genau hue 0 und kein Wert. Nicht die Farbe des notoriety-Streifens oder der Farbton der Kleidung. Dieser Parameter überprüft nicht die Farbe des getragenen Artikels.
- `classMask` — Namen von Regeln, die von UO.SetClassMask im selben Skript runtime vordefiniert wurden. Beispiel: „DTMH|hunter|spare“ – Priorität von links nach rechts; Ein Array von Strings ist ebenfalls zulässig. Irgendwelche Namen, Groß- und Kleinschreibung ist nicht wichtig. Zeilentrennzeichen: |, Komma oder ;. Jeder unbekannte Name/leere Element in der Liste hebt die Auswahl der gesamten Auswahl auf: Ergebnis 0, kein Angriff. Dies ist keine numerische Bitmaske: 7 bedeutet nicht drei Klassen. Ein fehlendes Argument, -1, "-1", "any", "all", oder eine leere Zeichenfolge deaktiviert den Klassenfilter separat. Mage/Tank/Archer sind nicht integriert: Ohne die Registrierung solcher Regeln gibt es keine Übereinstimmungen.
- `aliveOnly` — true/1 schließt mobiles mit IsDead != 0 aus; false/0 fügt diese Bedingung standardmäßig nicht hinzu. HP nicht mit Null vergleichen, nicht nach Leichengegenständen suchen und nicht garantieren, dass das Ziel nach der Beschwörung am Leben bleibt.
- `visibleOnly` — true/1 erfordert IsVisible=1 gemäß dem aktuellen Stand von ClassicUO; false/0 fügt standardmäßig keine Bedingung hinzu. Hierbei handelt es sich um die Sichtbarkeit des geladenen Objekts für den Kunden, nicht um eine Wand-/Sichtlinienprüfung. Zur geometrischen Prüfung gibt es einen separaten UO.CheckLOS mit Koordinaten; Der Server kann die Aktion dennoch ablehnen.

## Rückgabewert

Integer – serial des ausgewählten mobile oder 0, wenn kein geeignetes Ziel vorhanden ist oder classMask ungültig ist. Dies ist nicht die 1/0-Flagge, nicht die body/type, nicht die Entfernung oder Bestätigung des Schlags. Schauen Sie sich enemy <> 0 an; enemy = true vergleicht ID mit 1 und ist hier falsch. Wenn ID ungleich Null ist, kann der ClassicUO-Handler immer noch eine Bestätigung des Innocent-Angriffs anzeigen; Der Server kann die Aktion ablehnen.

## Verhalten

- Lokale Suche: nur bereits heruntergeladenes mobiles. Ignore wird berücksichtigt; self ist ausgeschlossen, mit Ausnahme des expliziten includeSelf=true in den Befehlen, die es unterstützen. Behälter und Gegenstände sind nicht mobiles.
- Die Bedingungen gelten zusammen (AND). Gültige Alternativen innerhalb von body/notoriety werden durch OR kombiniert. Die Suche ändert FindItem, FindCount und GetFoundItems nicht.
- In body/notoriety verwendet die Maske mit gültigen Zahlen genau diese: "any|5" begrenzt sie immer noch auf den Wert 5. Leere/ungültige Elemente neben gültigen Zahlen werden ignoriert. Ohne Einschränkung übertragen Sie -1 separat. Übertragen Sie diese Regel nicht auf classMask: Ein unbekannter Klassenname lehnt die gesamte Liste ab.
- Die Teams öffnen keinen Bereich der Welt, laufen nicht zum Ziel und prüfen nicht die Befahrbarkeit der Route. Zwischen der Auswahl und der Verarbeitung durch den Server kann sich der Zustand der Welt ändern.
- Die Übertragung von true und 1 ist für die Flags false und 0 gleichwertig. Andere Zahlen ungleich Null werden ebenfalls in true konvertiert, aber 8/9 sind keine separaten Modi; Verwenden Sie klares true/false.
- Der Name ist eine individuelle Bezeichnung, kein Serverberuf. Sie können die Regel DTMH, my_group oder ein anderes Wort nennen. Die Engine bestimmt Fertigkeiten/Klassen auf dem Server nicht anhand des Charakternamens.
- In required bedeutet ein type oder flaches Array mindestens eine Sache aus der Liste. Eine Reihe von Gruppen bedeutet: Sie benötigen mindestens eine Sache aus JEDER Gruppe. Zum Beispiel erfordert [Leder, Stäbe] Leder UND einen Stab. Hierbei handelt es sich um eine Reihe von Alternativen und nicht um die Verpflichtung, die gesamte aufgeführte Garderobe zu tragen.
- Jeder ausgerüstete Gegenstand von forbidden schließt den Charakter von dieser Regel aus, auch wenn required abgeschlossen ist. Leder plus das verbotene chain erfüllt nicht die Lederregel. Andere Regeln werden weiterhin getestet.
- Berücksichtigt werden nur beladene Gegenstände, die auf den Schichten 1..24 getragen werden, mit Ausnahme des Rucksacks 21. Der Inhalt des Rucksacks/der Truhe, der Halterung 25, des Lagers 26..28 und der Bank 29 gilt nicht als Kleidung. Vergleicht graphic/type; serial, Name und hue-Dinge werden hier nicht verwendet.
- Ohne die entsprechende geladene Ausrüstung stimmt die Liste nicht überein. Das Fehlen eines verbotenen Elements in den lokalen Daten beweist nicht, dass es auf dem Server nicht vorhanden ist, sofern der Server das Gerät noch nicht gesendet hat. Der Client errät keine versteckten Daten.
- Die Regeln gehören zu einem runtime-Skript, einschließlich seiner Funktionen und Include; werden nicht auf andere unabhängige Starts übertragen und nicht im Profil gespeichert. Definieren Sie diese bei einem erneuten Start erneut, beispielsweise durch die allgemeine Einrichtungsprozedur. Wiederholtes SetClassMask ersetzt die Regel mit demselben Namen erst, nachdem die neuen Daten vollständig überprüft wurden.
- Arrays werden bei der Registrierung kopiert. Durch Ändern des ursprünglichen Arrays wird die Regel nicht geändert: SetClassMask wiederholen. Mehrere Übereinstimmungsregeln werden durch die Reihenfolge der Namen in classMask aufgelöst. Es gibt keine Standard-Bekleidungstische für Kellner.
- Positionsargumente 1..9 werden unterstützt. Sie können den Schwanz weglassen; Um classMask anzugeben, müssen Sie die ersten sechs Argumente übergeben. Verwenden Sie den Namen VAR, um die Bedeutung jeder Position anzuzeigen.
- Ein Ziel wird ausgewählt und der Angriff wird einmal gesendet. Dies ist kein automatischer Kampfzyklus. Ohne classMask werden der Gerätefilter und die Artikellesung nicht durchgeführt.
- Zuerst allgemeine Filter, dann Priorität von links nach rechts, dann nearest. nearest=false behält weiterhin die Klassenpriorität, wählt jedoch innerhalb der ersten passenden Klasse den ersten mobile in der Liste des Clients aus.
- Der alte Versuch, in einem Namen/Titel nach einer Teilzeichenfolge zu suchen, wurde durch Geräteregeln ersetzt. Verschieben Sie solche Skripte nach explizitem SetClassMask; Der Name des Charakters identifiziert ihn nicht mehr als eine bestimmte Klasse.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. CompactAttackNearest

Analysiert neun Positionswerte und ihre Standardwerte.

Erstellt keinen eigenen Kampfzyklus.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactAttackNearest`.

#### 2. TryResolveClassRules

Löst alle Namen einmal in den Regel-Snapshot auf. Ein unbekannter Name lehnt die gesamte Liste ab.

Kein Ersatz durch leeren Filter oder Suche nach Namen mobile.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `TryResolveClassRules`.

#### 3. FilterMobiles

Ausgeschlossen sind self/Ignore; prüft distance, notoriety, body, maxZ, color, aliveOnly, visibleOnly.

Filter werden bis zur Klassenpriorität angewendet.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 4. GetWornTypes

Entfernt in einem Spielstream in einem Aufruf graphic getragener Gegenstände.

Durchläuft die Ausrüstung eines mobile, nicht alle Artikel der Welt; fordert nichts vom Server an.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetWornTypes`.

#### 5. SelectClassCandidate

Ein Durchgang durch die Kandidaten: die untere Klassennummer, dann die Distanz und serial.

Es ist nicht erforderlich, die Liste vollständig zu sortieren. Bei nearest=false wird der erste innerhalb der Klasse gespeichert.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SelectClassCandidate`.

#### 6. Attack

Ruft GameActions.Attack auf, inklusive routinemäßiger Bestätigung eines potenziell kriminellen Angriffs.

Das zurückgegebene ID bedeutet eine Zielauswahl und keinen erfolgreichen Schlag.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

Die Kosten hängen von der Anzahl der geladenen Kandidaten, deren Habseligkeiten und Regeln ab. Es gibt keine neuen Threads, keine Wartezeiten oder Netzwerkabfragen für Geräte.


## Beispiele

### Nächster Enemy in fünf Zellen: Kurzform

```vb
SUB Main()
    # 5 = Enemy von notoriety; 2. 5 = Radius, das sind unterschiedliche Parameter.
    VAR enemy = UO.AttackNearest(5, 5)
    IF enemy = 0 THEN
        # In diesem Fall gab es keinen Angriff.
        RETURN
    END IF
    # Wir merken uns ID des bereits ausgewählten Ziels für die nächsten Skriptaktionen.
    UO.AddObject("combat_target", enemy)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask deaktiviert, aliveOnly=false, visibleOnly=false. Um sicherzustellen, dass tote Personen ausgeschlossen werden, verwenden Sie das vollständige Formular unten.

### Nur gegebene Körper und gleiche Höhe: alle Flaggen ohne Klassen

```vb
SUB Main()
    # Jede Variable entspricht einer Anrufposition unten.
    VAR status = "5|6"          # Enemy oder Murderer, nicht 5th/6th Element.
    VAR radius = 8              # Radius 8 Zellen, keine Verzögerung.
    VAR bodies = "0x0190|0x0191" # Nur diese beiden body; kein Rüstungstyp.
    VAR heightTolerance = 0     # Der Z des Ziels muss mit dem Z des Spielers übereinstimmen.
    VAR chooseNearest = true    # Am nächsten gefiltert.
    VAR bodyHue = -1            # Hue-Körper sind nicht beschränkt; 0 würde hue 0 bedeuten.
    VAR equipmentClasses = -1   # Kein Kleidungs-/Klassenprioritätsfilter.
    VAR requireAlive = true
    VAR requireVisible = true
    VAR enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_same_height", enemy)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- maxZ=0 ist für strenge Höhenvergleiche nützlich, kann aber das Ziel auf einer Stufe abschneiden. visibleOnly überprüft die Wand nicht. Alle neun Argumente sind signiert; gibt ID zurück, nicht true.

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

### nearest=false: Erster in der Liste, nicht der am weitesten entfernte

```vb
SUB Main()
    # Eine Bestellung nach Entfernung ist nicht erforderlich; wir fordern Enemy, lebendig und sichtbar.
    VAR sortByDistance = false
    VAR target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true)
    IF target = 0 THEN
        RETURN
    END IF
    UO.AddObject("current_enemy", target)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 10 - Radius, 4 - zulässige Differenz Z, beide -1 nach dem Flag deaktivieren color und classMask. Die Reihenfolge der Kundenliste zwischen Weltaktualisierungen ist nicht garantiert. Für vorhersehbare Nähe verwenden Sie true.

### Benutzerdefinierte Gruppen neu anordnen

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

    # Gleiche Kleidung, aber jetzt ist der Jäger wichtiger als DTMH.
    VAR priority = "охотник|DTMH|тяжёлый"
    VAR enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("priority_enemy", enemy)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Lediglich die Reihenfolge der Beschriftungen ändert sich: Dem Client müssen keine neuen Bekleidungstabellen oder Namen hinzugefügt werden. Um zu verhindern, dass fallback schwer wird, entfernen Sie es von priority.

---

[ru](API-UO-AttackNearest) · [en](API-UO-AttackNearest-en) · [uk](API-UO-AttackNearest-uk) · [de](API-UO-AttackNearest-de) · [fr](API-UO-AttackNearest-fr) · [it](API-UO-AttackNearest-it) · [es](API-UO-AttackNearest-es) · [zh-tw](API-UO-AttackNearest-zh-tw) · [ja](API-UO-AttackNearest-ja) · [ko](API-UO-AttackNearest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

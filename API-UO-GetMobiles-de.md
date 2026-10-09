# UO.GetMobiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ruft das ID-Array der passenden geladenen Zeichen/NPC ab. Dies wird benötigt, wenn das Skript vor einer Aktion mehrere Ziele prüfen, ein eigenes Ziel auswählen, die Umgebung berechnen oder eine eigene Bedingung hinzufügen muss.

## Genaue Syntax

```text
UO.GetMobiles() -> Any
UO.GetMobiles(distance:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```

## Parameter

- `distance` — Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt die gleiche Zelle X/Y. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `notoriety` — Vom Server empfangener Zeichenbeziehungsstatus: 0 – unbekannt, 1 – Innocent, 2 – Ally, 3 – Gray, 4 – Criminal, 5 – Enemy, 6 – Murderer, 7 – Invulnerable. Die Zahl bedeutet einen Status; "5|6" oder ein Array von Zahlen – eine der oben genannten. Es liegt nicht an der Farbe der Kleidung oder der Klasse. Eine negative Zahl (normalerweise -1), 0xFFFF, "any", eine leere Zeichenfolge oder ein leeres Array deaktiviert diesen Filter separat. Eine ungültige Zeichenfolge ohne gültige Zahlen findet niemanden. Die Reihenfolge der Status legt keine Priorität fest. Der 5-Filter wählt Enemy aus und wählt nicht automatisch ein beliebiges NPC/Monster aus. Die tatsächlichen Werte hängen vom Server ab.
- `body` — Graphic Körper des Charakters/NPC, nicht ID eines bestimmten Charakters und nicht type der getragenen Rüstung. Eine Zahl, eine hex-Zeichenfolge, eine "0x0190|0x0191"-Zeichenfolge oder ein Zahlenarray. 0x0190 (400) – menschlich männlich; 0x0191 (401) – weiblicher Mensch. Die Maske vereint beide Körper. Die Liste umfasst nicht automatisch andere Rassen, Geister oder Transformationen; [Tabelle der Normkörper](API-human). Eine negative Zahl (standardmäßig -1), 0xFFFF, "any", eine leere Zeichenfolge oder ein leeres Array separat – ein beliebiger Körper. Unbekannter Text ohne gültige Nummer führt zu einem leeren Ergebnis.
- `maxZ` — Maximales abs(Z Ziel – Z deines Charakters) inklusive, in Einheiten der Z Welt. Dabei handelt es sich nicht um die Anzahl der Stockwerke oder Zellen X/Y. maxZ=4 mit Z-Spieler. 10 ermöglicht Z-Ziele. 6..14; 0 erfordert genau die gleiche Höhe. Standardmäßig/für eine negative Zahl wird UO.FindVertical() verwendet. Auf der Treppe kann gleich Z das gewünschte Ziel eliminiert werden. Auch ein kleiner Unterschied Z beweist nicht die Zugänglichkeit des Bodens.
- `nearest` — true/1 sortiert das Array vom nächsten zum entferntesten, dann nach serial, wenn gleich. false/0 behält standardmäßig die Client-Reihenfolge bei. Dabei handelt es sich nicht um einen zusätzlichen Radius oder die Auswahl eines Objekts.
- `includeSelf` — Mit true/1 können Sie self aktivieren, wenn alle anderen Filter und Ignore dies zulassen. false/0 schließt self standardmäßig aus. Die Einbeziehung garantiert daher nicht das Vorhandensein von self.
- `aliveOnly` — true/1 schließt mobiles mit IsDead != 0 aus; false/0 fügt diese Bedingung standardmäßig nicht hinzu. HP nicht mit Null vergleichen, nicht nach Leichengegenständen suchen und nicht garantieren, dass das Ziel nach der Beschwörung am Leben bleibt.
- `visibleOnly` — true/1 erfordert IsVisible=1 gemäß dem aktuellen Stand von ClassicUO; false/0 fügt standardmäßig keine Bedingung hinzu. Hierbei handelt es sich um die Sichtbarkeit des geladenen Objekts für den Kunden, nicht um eine Wand-/Sichtlinienprüfung. Zur geometrischen Prüfung gibt es einen separaten UO.CheckLOS mit Koordinaten; Der Server kann die Aktion dennoch ablehnen.

## Rückgabewert

Array<Integer> - serial mobiles. Ein leeres Array bedeutet, dass es keine Übereinstimmungen gibt; Überprüfen Sie GetArrayLength vor targets[0]. Nicht body/type, nicht total HP, nicht 1/0. Die Form ohne Argumente gilt weiterhin für FindDistance/FindVertical/Ignore und schließt self aus.

## Verhalten

- Lokale Suche: nur bereits heruntergeladenes mobiles. Ignore wird berücksichtigt; self ist ausgeschlossen, mit Ausnahme des expliziten includeSelf=true in den Befehlen, die es unterstützen. Behälter und Gegenstände sind nicht mobiles.
- Die Bedingungen gelten zusammen (AND). Gültige Alternativen innerhalb von body/notoriety werden durch OR kombiniert. Die Suche ändert FindItem, FindCount und GetFoundItems nicht.
- In body/notoriety verwendet die Maske mit gültigen Zahlen genau diese: "any|5" begrenzt sie immer noch auf den Wert 5. Leere/ungültige Elemente neben gültigen Zahlen werden ignoriert. Ohne Einschränkung übertragen Sie -1 separat. Übertragen Sie diese Regel nicht auf classMask: Ein unbekannter Klassenname lehnt die gesamte Liste ab.
- Die Teams öffnen keinen Bereich der Welt, laufen nicht zum Ziel und prüfen nicht die Befahrbarkeit der Route. Zwischen der Auswahl und der Verarbeitung durch den Server kann sich der Zustand der Welt ändern.
- Die Übertragung von true und 1 ist für die Flags false und 0 gleichwertig. Andere Zahlen ungleich Null werden ebenfalls in true konvertiert, aber 8/9 sind keine separaten Modi; Verwenden Sie klares true/false.
- Positionsargumente 0..8 werden unterstützt. classMask und color sind in diesem Befehl nicht enthalten; Übernehmen Sie hier nicht die Reihenfolge der Argumente AttackNearest.
- Array – Schnappschuss ID. Das Ziel kann später verschwinden; Überprüfen Sie Exists erneut, wenn zwischen der Suche und der Aktion eine Wartezeit lag. Nichts greift von alleine an.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. CompactGetMobiles

Analysiert 0..8-Argumente; nearest ist standardmäßig false.

Übergibt Filter ohne die Parameter classMask und color.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

#### 2. FilterMobiles

Durchläuft das geladene mobiles und wendet die Bedingungen an.

Baut keine Route und sendet keinen Angriff.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 3. CompactGetMobiles

Wenn nearest=true nach Entfernung und serial sortiert, wird ein Array mit Werten Integer erstellt.

Eine leere Suche gibt ein Array der Länge 0 zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

Dabei handelt es sich um eine lokale Liste von Objekten und nicht um eine serverseitige Anfrage für die gesamte Kartenpopulation.


## Beispiele

### Wählen Sie den engsten Verbündeten aus und aktivieren Sie die Funktion „Folgen“.

```vb
SUB Main()
    VAR radius = 12
    VAR allyStatus = 2    # Ally; vom Server zugewiesen.
    VAR anyBody = -1
    VAR maxHeight = 8
    VAR nearestFirst = true
    VAR includeMe = false
    VAR livingOnly = true
    VAR visibleOnly = true
    VAR allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly)
    IF GetArrayLength(allies) = 0 THEN
        RETURN
    END IF
    UO.AddObject("leader", allies[0])
    # Die Entfernung Follow=2 ist eine von der radius=12-Suche getrennte Einstellung.
    UO.Follow(allies[0], 2, false)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- nearestFirst=true macht allies[0] zum engsten Verbündeten. Follow beinhaltet Hintergrundlaufen; UO.Follow(0) stoppt. Der Name/die Klasse des Verbündeten wird durch diesen Befehl nicht bestimmt.

### Zählen Sie gefährliche Ziele und wählen Sie eine Aktion basierend auf ihrer Anzahl

```vb
SUB Main()
    # Status 5/6, Radius 5, beliebiger Körper, Differenz von Z zu 4, ohne Sortierung/self.
    VAR enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true)
    VAR count = GetArrayLength(enemies)
    IF count = 1 THEN
        UO.Attack(enemies[0])
    ELSEIF count > 1 THEN
        # Bei mehreren Zielen löst dieses Szenario keinen Angriff aus.
        UO.Alarm()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Hier ist nearest=false angebracht: Der Zähler ist wichtig. GetArrayLength ist die Anzahl der mobiles, nicht die Anzahl der Elemente im Stapel. Alarm druckt eine Benachrichtigung im Journal.

### Liste auf derselben Zelle und Höhe, einschließlich sich selbst

```vb
SUB Main()
    # Wir begrenzen sowohl X/Y als auch Z, danach zählen wir die verbleibenden Zeichen.
    VAR sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false)
    VAR i = 0
    VAR others = 0
    WHILE i < GetArrayLength(sameCell)
        IF sameCell[i] <> UO.GetSerial("self") THEN
            others += 1
        END IF
        i += 1
    WEND
    IF others > 0 THEN
        UO.Alarm()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- distance=0 – identisch X/Y, maxZ=0 – identisch Z. body ist auf zwei graphic beschränkt. includeSelf=true erlaubt self, muss aber trotzdem zu body und aliveOnly passen. Das Beispiel meldet andere Zeichen auf demselben Feld.

---

[ru](API-UO-GetMobiles) · [en](API-UO-GetMobiles-en) · [uk](API-UO-GetMobiles-uk) · [de](API-UO-GetMobiles-de) · [fr](API-UO-GetMobiles-fr) · [it](API-UO-GetMobiles-it) · [es](API-UO-GetMobiles-es) · [zh-tw](API-UO-GetMobiles-zh-tw) · [ja](API-UO-GetMobiles-ja) · [ko](API-UO-GetMobiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

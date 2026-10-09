# UO.FindMan

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Findet einen serial nach notoriety, Distanz, Höhe, Körper und hue. Wird zur Vorauswahl eines Ziels ohne automatischen Angriff verwendet.

## Genaue Syntax

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```

## Parameter

- `notoriety` — Vom Server empfangener Zeichenbeziehungsstatus: 0 – unbekannt, 1 – Innocent, 2 – Ally, 3 – Gray, 4 – Criminal, 5 – Enemy, 6 – Murderer, 7 – Invulnerable. Die Zahl bedeutet einen Status; "5|6" oder ein Array von Zahlen – eine der oben genannten. Es liegt nicht an der Farbe der Kleidung oder der Klasse. Eine negative Zahl (normalerweise -1), 0xFFFF, "any", eine leere Zeichenfolge oder ein leeres Array deaktiviert diesen Filter separat. Eine ungültige Zeichenfolge ohne gültige Zahlen findet niemanden. Die Reihenfolge der Status legt keine Priorität fest. Der 5-Filter wählt Enemy aus und wählt nicht automatisch ein beliebiges NPC/Monster aus. Die tatsächlichen Werte hängen vom Server ab.
- `distance` — Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt die gleiche Zelle X/Y. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `nearest` — Standardmäßig true/1 – der nächste, wenn der Abstand gleich ist, der kleinere serial; false/0 ist der erste auf der Liste des Kunden, nicht der am weitesten entfernte.
- `maxZ` — Maximales abs(Z Ziel – Z deines Charakters) inklusive, in Einheiten der Z Welt. Dabei handelt es sich nicht um die Anzahl der Stockwerke oder Zellen X/Y. maxZ=4 mit Z-Spieler. 10 ermöglicht Z-Ziele. 6..14; 0 erfordert genau die gleiche Höhe. Standardmäßig/für eine negative Zahl wird UO.FindVertical() verwendet. Auf der Treppe kann gleich Z das gewünschte Ziel eliminiert werden. Auch ein kleiner Unterschied Z beweist nicht die Zugänglichkeit des Bodens.
- `body` — Graphic Körper des Charakters/NPC, nicht ID eines bestimmten Charakters und nicht type der getragenen Rüstung. Eine Zahl, eine hex-Zeichenfolge, eine "0x0190|0x0191"-Zeichenfolge oder ein Zahlenarray. 0x0190 (400) – menschlich männlich; 0x0191 (401) – weiblicher Mensch. Die Maske vereint beide Körper. Die Liste umfasst nicht automatisch andere Rassen, Geister oder Transformationen; [Tabelle der Normkörper](API-human). Eine negative Zahl (standardmäßig -1), 0xFFFF, "any", eine leere Zeichenfolge oder ein leeres Array separat – ein beliebiger Körper. Unbekannter Text ohne gültige Nummer führt zu einem leeren Ergebnis.
- `color` — Hue von mobile selbst: Integer oder numerische/hex-Zeichenfolge. Negative Zahl (standardmäßig -1) und 0xFFFF – beliebig hue; 0 ist genau hue 0 und kein Wert. Nicht die Farbe des notoriety-Streifens oder der Farbton der Kleidung. Dieser Parameter überprüft nicht die Farbe des getragenen Artikels.
- `includeSelf` — true/1 erlaubt self, wenn andere Filter erfüllt sind; false/0 schließt standardmäßig aus. Ignore gilt auch für self.

## Rückgabewert

Integer serial oder 0 ohne Ergebnis. Schauen Sie sich id <> 0 an; Dies ist kein Boolean und keine Menge. Ändert FindItem/FindCount/GetFoundItems nicht und startet keinen Angriff.

## Verhalten

- Lokale Suche: nur bereits heruntergeladenes mobiles. Ignore wird berücksichtigt; self ist ausgeschlossen, mit Ausnahme des expliziten includeSelf=true in den Befehlen, die es unterstützen. Behälter und Gegenstände sind nicht mobiles.
- Die Bedingungen gelten zusammen (AND). Gültige Alternativen innerhalb von body/notoriety werden durch OR kombiniert. Die Suche ändert FindItem, FindCount und GetFoundItems nicht.
- In body/notoriety verwendet die Maske mit gültigen Zahlen genau diese: "any|5" begrenzt sie immer noch auf den Wert 5. Leere/ungültige Elemente neben gültigen Zahlen werden ignoriert. Ohne Einschränkung übertragen Sie -1 separat. Übertragen Sie diese Regel nicht auf classMask: Ein unbekannter Klassenname lehnt die gesamte Liste ab.
- Die Teams öffnen keinen Bereich der Welt, laufen nicht zum Ziel und prüfen nicht die Befahrbarkeit der Route. Zwischen der Auswahl und der Verarbeitung durch den Server kann sich der Zustand der Welt ändern.
- Die Übertragung von true und 1 ist für die Flags false und 0 gleichwertig. Andere Zahlen ungleich Null werden ebenfalls in true konvertiert, aber 8/9 sind keine separaten Modi; Verwenden Sie klares true/false.
- Genaue Reihenfolge: notoriety, distance, nearest, maxZ, body, color, includeSelf. Anders als AttackNearest und GetMobiles.
- Es gibt keine Parameter classMask, aliveOnly oder visibleOnly. Überprüfen Sie ggf. das gefundene ID separat; Um zwischen allen lebenden/sichtbaren auszuwählen, verwenden Sie GetMobiles, damit der nächstgelegene tote den Rest nicht verdeckt.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. CompactFindMan

Analysiert 1..7-Argumente.

Wendet allgemeine Filter über FilterMobiles an.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindMan`.

#### 2. FilterMobiles

Gibt den passenden mobiles zurück.

Wenn nearest=true, dann nach Entfernung sortieren und serial; FirstOrDefault gibt ID/0 zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

Die Durchsuchung hat nicht den Nebeneffekt eines Angriffs.


## Beispiele

### Finde und rette den engsten Verbündeten

```vb
SUB Main()
    # Die Suche greift nichts an: Wir speichern das Ergebnis für die nächste Aktion.
    VAR ally = UO.FindMan(2, 12)
    IF ally = 0 THEN
        RETURN
    END IF
    UO.AddObject("ally_nearby", ally)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 2 - Ally, 12 - Radius. Der Rest: nearest=true, maxZ=FindVertical(), alle body/hue, self ausgeschlossen. Das Team rettet nur das Ziel, greift nicht an.

### Geben Sie jede Bedingung an, bevor Sie fortfahren

```vb
SUB Main()
    # Hier kommt nearest an dritter Stelle: Die Reihenfolge ist anders als bei AttackNearest.
    VAR status = 5
    VAR radius = 8
    VAR nearest = true
    VAR height = 4
    VAR bodies = "0x0190|0x0191"
    VAR bodyHue = -1
    VAR includeMe = false
    VAR enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe)
    IF enemy <> 0 THEN
        IF UO.IsDead(enemy) = 0 THEN
            UO.Attack(enemy)
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- IsDead wurde separat geprüft. body gibt Körper an; bodyHue=-1 beschränkt sie nicht auf hue. Dieses Team klassifiziert nicht nach Kleidung.

### Finden Sie den ersten mobile mit einem bestimmten hue

```vb
SUB Main()
    VAR chosenHue = 0x0455 # Beispiel hue BODY; durch den gewünschten Wert ersetzen.
    VAR mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false)
    IF mobile = 0 THEN
        RETURN
    END IF
    # Wir speichern es zur Einsichtnahme/weiteren Skripten, es erfolgt kein Angriff.
    UO.AddObject("body_hue_match", mobile)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der erste -1 deaktiviert notoriety, der zweite -1 deaktiviert body. false in der dritten Position schaltet die Sortierung aus; der letzte false schließt self aus. Hue Kleidung wird nicht überprüft.

---

[ru](API-UO-FindMan) · [en](API-UO-FindMan-en) · [uk](API-UO-FindMan-uk) · [de](API-UO-FindMan-de) · [fr](API-UO-FindMan-fr) · [it](API-UO-FindMan-it) · [es](API-UO-FindMan-es) · [zh-tw](API-UO-FindMan-zh-tw) · [ja](API-UO-FindMan-ja) · [ko](API-UO-FindMan-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.FindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sucht nach heruntergeladenen Elementen oder mobiles über mehrere type/hue. Gibt den ersten serial als Zeichenfolge zurück und speichert das gesamte geordnete Ergebnis für FindItem, FindCount und GetFoundItems.

## Genaue Syntax

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```

## Parameter

- `list` — Nicht leerer Satzname AddFindList; oder ein flaches Array numerischer type; oder eine durch |, Komma, Semikolon oder Leerzeichen getrennte Zeichenfolge, z. B. "0x0EED|0x0F7A". Array-/String-Typen verwenden beliebige hue. [type,hue]-Paare innerhalb eines Arrays werden nicht unterstützt; Erstellen Sie für hue einen benannten Satz. Die Reihenfolge der Einträge bestimmt die Priorität. Der Graphic/type des Artikels ist entweder body mobile, nicht sein serial. Normalerweise Integer 0..65535, einschließlich 0x0EED; -1 oder 0xFFFF bedeutet bei der Suche ein beliebiges type. Geben Sie einen Wert pro Eintrag an. Mehrere Typen werden durch separate Aufrufe hinzugefügt.
- `container` — Standard -1: Gegenstände, deren Stammcontainer ein Charakter ist (einschließlich verschachtelter Taschen und Ausrüstung). "my" = -1. ground, "ground", UO.Ground(), numerisch 0 oder 1 wählen die Welt aus: Gegenstände am Boden und mobiles, außer self. Container "backpack" oder serial >1 sucht nur nach direktem Inhalt, ohne Rekursion. Der Objektalias wird in serial aufgelöst; Ein falscher Alias ​​kann 0 ergeben. Überprüfen Sie ihn daher vorab mit GetSerial.
- `distance` — Nicht negativer Zellradius gemäß max(abs(dx),abs(dy)); diagonal - eine Zelle. Beeinflusst die Suche nach ground; Der direkte Inhalt des Behälters ist nicht durch die Entfernung begrenzt. Standardmäßig und mit einem negativen Argument wird UO.FindDistance() verwendet. 0 – das gleiche X/Y.
- `notoriety` — Standard -1, beliebiger Code. Eine Zahl, eine Zeichenfolge "5|6" oder ein flaches Zahlenarray gibt die zulässigen Codes mobiles an; Mit diesem Filter werden Items ausgeschlossen. Codes: 0 unbekannt, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable; Die Bedeutung der Beziehung wird vom Server bestimmt. Eine leere Maske/any/-1 ohne spezifische Codes begrenzt nicht. Beim Mischen von wildcard und Codes bleiben die spezifischen Codes eine Einschränkung. Nicht-numerische Token werden neben gültigen ignoriert; Eine Maske nur aus fehlerhaften Token findet nichts.
- `nearest` — Der Standardwert ist FALSE. FALSE/0: Schreibpriorität zuerst list, dann niedrigere Priorität serial. TRUE/1: Zuerst Entfernung, dann Aufnahmepriorität, dann serial. Dies ist eine Bestellung, kein zusätzlicher Filter.
- `maxZ` — Akzeptabler absoluter Unterschied zwischen Z und dem Zeichen inklusive. Standardmäßig oder wenn das Argument negativ ist, wird UO.FindVertical() verwendet; 0 erlaubt nur das gleiche Z. Für einen expliziten serial-Container > 1 nehmen Sie Z des geladenen Containers (wenn keiner vorhanden ist, Z-Dinge); für andere Modi - Z-Kandidat. Die Koordinaten des Dings in gump entsprechen nicht der Höhe der Welt.
- `includeIgnored` — Standardmäßig werden FALSE: serial von Ignore eines bestimmten runtime ausgeschlossen. TRUE/1 bezieht sie nur in diese Suche ein und löscht Ignore nicht.

## Rückgabewert

String: hex-serial des ersten Ergebnisses (zum Beispiel "0x40000011") oder die leere Zeichenfolge "", wenn es keine Übereinstimmungen gibt. Dies ist ID, nicht type, Menge und nicht Boolean: Überprüfen Sie result <> "", nicht result = TRUE. Bei einer normalen, nicht leeren Anfrage speichert FindItem dasselbe ID als Zahl, FindCount() – die Anzahl der distinct-Objekte, GetFoundItems() – ein Array ihrer numerischen serial.

## Verhalten

- Positionsargumente 1 bis 7; Sie können nur den Schwanz überspringen. Um maxZ anzugeben, übergeben Sie die vorhergehenden Argumente explizit. Die Suche erfolgt synchron basierend auf dem lokal geladenen Zustand: Der Container wird nicht geöffnet, Inhalte werden nicht geladen, die Sichtlinie/Verfügbarkeit wird nicht überprüft und es erfolgt kein Angriff.
- Jedes Objekt wird einmal einbezogen, auch wenn es mehreren Regeln entspricht. Seine Priorität ist der erste übereinstimmende Eintrag. Der unbekannte Name versucht, als Typzeichenfolge analysiert zu werden. unlesbar type/hue führt zu einem Konvertierungsfehler.
- Eine nicht leere Abfrage löscht vorherige FindItem/FindCount/GetFoundItems vor der Auswahl; Keine Übereinstimmungen hinterlassen leere Ergebnisse. Ausnahme: Ein leeres Array oder eine leere Zeichenfolge list gibt "" VOR dem Aufruf der Suche zurück und behält die vorherigen Ergebnisse bei. Betrachten Sie FindCount nach einem solchen Aufruf nicht als neues Ergebnis.
- Durch das Ändern der Definitionen von AddFindList/ClearFindList/DeleteFindList wird der bereits gefundene Satz nicht geändert. Eine weitere Suche in diesem runtime ersetzt FindItem und das gesamte Array. Speichern Sie daher GetFoundItems vor der verschachtelten Suche.
- Die Definitionen liegen im angegebenen Skriptzustand runtime vor. Unabhängig davon verfügt runtime über ein eigenes Set. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Set erneut bereitzustellen, rufen Sie zunächst ClearFindList("name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als "3821" gespeichert, die Zeichenfolge "0x0EED" wird als "0x0EED" gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht genau den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. CompactFindList

Löst eine benannte Liste auf oder analysiert Typen, ersetzt defaults; Konvertiert den Container und die Maske notoriety.

Überträgt einzelne Arrays type/hue und alle Einschränkungen nach bridge.FindList; Aus serial wird eine hex-Zeichenfolge.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindList`.

#### 2. ParseIntMask

Sammelt erlaubte Codes; Die invalid-only-Maske erhält einen speziellen Negativmarker.

Diese Markierung sollte keine Übereinstimmungen und keine uneingeschränkte Suche anzeigen.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 3. FindList

Setzt vorherige Ergebnisse zurück, prüft type/hue, Container, Ignore, Distanz, Z und notoriety.

Wählt nur geladene Objekte aus; Die invalid-only-Maske hinterlässt sofort ein leeres Ergebnis.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

#### 4. MatchesFindContainer

Unterscheidet zwischen der Wurzel des eigenen Inventars, dem Boden und dem direkten Inhalt des angegebenen Containers.

Der Radius wird im ground-Modus angewendet.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MatchesFindContainer`.

#### 5. RegisterFound

Schreibt nach dem Sortieren das passende serial und die Anzahl der Einheiten in das Gesamtergebnis.

Der erste serial gibt den Rückgabewert an; Doppelte Objekte werden nicht hinzugefügt.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RegisterFound`.

Der BASIC-Helfer unten zeigt die Einrichtung und Verwendung des Ergebnisses; Die Durchquerung der weltweiten internen Sammlungen bleibt innerhalb des Clients.


## Beispiele

### Wählen Sie eine Ressource nach Priorität aus und verschieben Sie einen Stapel

```vb
SUB BuildLoot()
    # Das Löschen nur unseres Sets verhindert Duplikate bei einem erneuten Aufruf.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    VAR item = UO.FindList("loot", ground, 2, -1, FALSE, 5)
    IF item = "" THEN
        RETURN
    END IF
    # count=0: der gesamte ausgewählte Stapel. Der Server prüft die Möglichkeit der Übertragung.
    VAR accepted = UO.MoveItem(item, 0, "backpack")
    IF accepted = 0 THEN
        UO.Print("Move was not accepted")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Bei FALSE hat Gold auch aus größerer Entfernung Vorrang vor dem zweiten type. Der Radius 2 und maxZ=5 begrenzt die Kandidaten; Sie garantieren nicht das Recht, die Sache abzuholen.
- Dies ist eine echte Spielaktion: Nur der erste gefundene Gegenstand wird übertragen. Das Ergebnis MoveItem bedeutet nicht, dass der Server den gesamten Umzug bestätigt hat.

### Speichern Sie das nächstgelegene mobile von zwei notoriety

```vb
SUB Main()
    # Eine Zeichenfolge von Typen ohne benannte Liste, beliebig hue.
    VAR target = UO.FindList("0x0190|0x0191", ground, 12, "5|6", TRUE, 10, FALSE)
    IF target <> "" THEN
        UO.AddObject("candidate", target)
        UO.Print("Candidate: " + UO.GetName(target))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Sieben Parameter: zwei body, Welt, Radius 12, Codes 5 oder 6, nächster zuerst, Differenz Z nicht größer als 10, ignoriert ausgeschlossen. Es gibt nur Auswahl und Speicherung; Das angreifende Skript muss separat prüfen, ob geeignete Bedingungen vorliegen.

### Zählen Sie Bestände verschiedener Typen aus einem Array

```vb
SUB Main()
    DIM types[1]
    types[0] = 0x0EED
    types[1] = 0x0F7A
    VAR first = UO.FindList(types, "backpack")
    VAR total = 0
    IF first <> "" THEN
        VAR items = UO.GetFoundItems()
        FOR EACH item IN items
            # ID -> Menge dieses bestimmten Stapels.
            total += UO.FindCount(item)
        NEXT
    END IF
    IF total < 100 THEN
        UO.Print("Stock below limit: " + CStr(total))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- DIM types[1] erstellt in dieser Engine die Indizes 0 und 1. Die Einheiten der beiden Typen werden summiert, nicht die Anzahl der Stapel. backpack ist auf direkte Inhalte beschränkt; Eingelegte Taschen gehören hier nicht zum Lieferumfang.

---

[ru](API-UO-FindList) · [en](API-UO-FindList-en) · [uk](API-UO-FindList-uk) · [de](API-UO-FindList-de) · [fr](API-UO-FindList-fr) · [it](API-UO-FindList-it) · [es](API-UO-FindList-es) · [zh-tw](API-UO-FindList-zh-tw) · [ja](API-UO-FindList-ja) · [ko](API-UO-FindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

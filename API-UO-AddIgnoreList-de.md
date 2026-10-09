# UO.AddIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bereitet einen benannten Satz von Dingen vor, die bei der Suche übersprungen werden sollten: Wählen Sie beispielsweise kein Gold oder keine Dinge einer bestimmten Farbe aus. Die Regel wird durch type und hue festgelegt und gilt daher für alle geeigneten Objekte, auch für die, die später erschienen. Aktivieren Sie nach der Einrichtung das Wählen über SelectIgnoreList.

## Genaue Syntax

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Parameter

- `list` — Ein beliebiger, nicht leerer Name, zum Beispiel "loot_skip". Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist nicht der Name des Elements, nicht serial des Containers und nicht der Name von FindList.
- `type` — Graphic/type Artikel oder body mobile. Zum Beispiel ist 0x0EED Gold, 0x0191 ist ein weiblicher menschlicher Körper. Zahl oder numerische Zeichenfolge ("0x0EED", "3821"); -1/anderes Negativ/0xFFFF – beliebig type. Werte größer als 65535 sind nicht zulässig. Fügen Sie für mehrere type mehrere Regeln hinzu.
- `color` — Hue: 0 – nur unlackiert, 0x0044 – Beispiel für eine exakte Farbe; negativ oder 0xFFFF - beliebig. Werte größer als 65535 sind nicht zulässig. In Add ist der Standardwert -1. Type und hue innerhalb einer Regel werden durch eine UND-Bedingung verbunden; andere Regeln - ODER.

## Rückgabewert

Unit – kein Wert. Verwendung als separate Zeile ohne VAR result = und ohne Prüfung =True. Der Befehl ändert den lokalen Filter; gibt die Anzahl der Elemente nicht zurück und sendet nichts an den Server.

## Verhalten

- Fügt der durch das FIRST-Argument angegebenen Liste hinzu, unabhängig von der aktuell ausgewählten Liste. Wiederholte numerisch identische Paare werden nicht dupliziert.
- Die benannte Liste enthält die Regeln graphic/type + hue, und die reguläre Liste Ignore enthält die spezifischen serial. Dabei handelt es sich um verschiedene Filter: Sie werden kombiniert, wenn die Suche sie unterstützt. Objekte bleiben sichtbar und direkt zugänglich UseObject/MoveItem; Dies ist kein Hide und kein Handlungsverbot.
- Beim Listennamen wird die Groß-/Kleinschreibung nicht beachtet. Randräume werden entfernt. Eine benannte Liste ist aktiv, zunächst default. AddIgnoreList wählt es nicht automatisch aus. SelectIgnoreList("") deaktiviert nur den benannten Filter.
- Die Regeln gelten für neue Suchanfragen, einschließlich der hochgeladenen Elemente, NACHDEM sie hinzugefügt wurden. Das bereits empfangene Array und das vorherige Ergebnis FindCount werden erst bei einer erneuten Suche neu berechnet. Wählen Sie keine Liste mit der Regel -1,-1 aus, es sei denn, Sie möchten alles ausschließen.
- Der Filter berücksichtigt FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx und erweiterte Auswahlen GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, wo es bereitgestellt wird, umgeht sowohl serial als auch type/hue. Die vollständige Aufzählung GetContent/GetEquipment, GetWorldItems() ohne Argumente und die verbale Aufzählung FindMobile(human,near,...) verwenden diese Regeln nicht.
- GetIgnoreList gibt nur explizit hinzugefügtes serial zurück; Die Zeilen der benannten Liste sind in diesem Array nicht enthalten. IgnoreReset löscht den gesamten serial-Filter, IgnoreOff(serial) löscht eine serial-Ausnahme; Die genannten Regeln bleiben erhalten. ClearIgnoreList() ohne Argumente löscht beide Ansichten.
- Der Status gehört zum allgemeinen Status der Client-Profilskripte. Die Änderung wirkt sich auf andere Skripte mit diesem Status aus. Die Einstellungen sind im gespeicherten Snapshot enthalten. Nach der Änderung der Regeln kann ein anderes Skript bereits eine Suche mit dem zuvor erstellten Snapshot durchführen – bei der nächsten Suche wird das Update angezeigt.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteLegacyManualAlias

Analysiert den Listennamen und die numerischen Argumente. ruft Add/Remove/Clear auf oder ändert SelectedIgnoreList.

Unit: kein Wert. Fragt den Server nicht ab und verschiebt keine Elemente.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

Die Suche erhält einmalig einen unveränderlichen Schnappschuss der ausgewählten Liste.

Das serial-Set wächst nicht, wenn neue Elemente geladen werden. Ein leerer Name deaktiviert den benannten Filter.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

Überprüft genaue type/hue und Masken aller type/hue.

Zahlenpaare werden überprüft, ohne dass Zeichenfolgen für jedes Objekt analysiert werden.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

Kombiniert die Regeln der ausgewählten Liste mit dem serial-Filter und anderen Suchbedingungen.

Das ausgeschlossene Objekt ist nicht im neuen Ergebnis/Zähler enthalten.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

Wendet einen Snapshot des gleichnamigen Filters auf die Zeilen des ausgewählten FindList an.

Der includeIgnored-Modus umgeht sowohl benannte Regeln als auch serial-Ausnahmen.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

Die Beispiele trennen die Listenkonfiguration von der Listeneinbindung und von der Suche. Die Namen der Listen sind willkürlich; 0x0EED ist graphic aus Gold, nicht ID aus einem separaten Stapel.


## Beispiele

### Überspringen Sie alle Goldstapel, wenn Sie auf dem Boden suchen

```vb
SUB Main()
    UO.AddIgnoreList("loot_skip", 0x0EED)
    UO.SelectIgnoreList("loot_skip")
    # Wir suchen nach verbliebenem type und nicht nach bestimmtem Gold.
    VAR item = UO.FindType(-1, -1, "ground")
    IF item = "" THEN
        UO.Print("No unignored ground object found")
        RETURN
    END IF
    UO.AddObject("next_loot", item)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- loot_skip ist der Name des Sets. Das weggelassene color bedeutet ein beliebiges hue. FindType gibt hex zurück – die Zeichenfolge ID oder die leere Zeichenfolge; hier wird das Ergebnis unter next_loot gespeichert und der Artikel nicht verschoben. Auf der Suche nach Land kann man auch mobile finden.

### Schließen Sie nur eine Farbe der Robe aus

```vb
SUB Main()
    # 0x1F03 - graphic Roben; 0x0044 ist ein Beispiel für eine geschützte Farbe. Robu ermöglicht eine weitere hue-Suche. Dies ist ein Schutz vor Auswahl durch Filtersuche, nicht vor direktem MoveItem über dem bekannten ID.
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044)
    UO.SelectIgnoreList("keep_colored")
    VAR robe = UO.FindType(0x1F03, -1, "backpack")
    IF robe <> "" THEN
        UO.AddObject("candidate_robe", robe)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x1F03 - graphic Roben; 0x0044 ist ein Beispiel für eine geschützte Farbe. Robu ermöglicht eine weitere hue-Suche. Dies ist ein Schutz vor Auswahl durch Filtersuche, nicht vor direktem MoveItem über dem bekannten ID.

### Erstellen Sie zwei unabhängige Sets und fügen Sie eines hinzu

```vb
SUB Main()
    UO.AddIgnoreList("skip_gold", 0x0EED)
    UO.AddIgnoreList("skip_robes", 0x1F03)
    UO.SelectIgnoreList("skip_gold")
    # Bisher ist nur Gold ausgeschlossen. Dies ist keine Vereinigung zweier Listen.
    UO.SelectIgnoreList("skip_robes")
    # Roben sind jetzt ausgeschlossen; Der Goldfilter ist nicht mehr aktiv.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Regeln werden in beiden Listen gespeichert. Um sowohl Gold als auch Roben gleichzeitig auszuschließen, fügen Sie beide type zu einer Liste hinzu.

---

[ru](API-UO-AddIgnoreList) · [en](API-UO-AddIgnoreList-en) · [uk](API-UO-AddIgnoreList-uk) · [de](API-UO-AddIgnoreList-de) · [fr](API-UO-AddIgnoreList-fr) · [it](API-UO-AddIgnoreList-it) · [es](API-UO-AddIgnoreList-es) · [zh-tw](API-UO-AddIgnoreList-zh-tw) · [ja](API-UO-AddIgnoreList-ja) · [ko](API-UO-AddIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

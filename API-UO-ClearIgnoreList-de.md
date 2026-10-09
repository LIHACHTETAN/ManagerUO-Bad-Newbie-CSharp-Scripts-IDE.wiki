# UO.ClearIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Setzt Suchausnahmen zurück. Mit dem Namen - nur ein Satz type/hue. Keine Argumente – alle benannten Mengen und alle über Ignore hinzugefügten serial. Es ist sinnvoll, eine neue Sortierung mit sauberen Regeln zu beginnen.

## Genaue Syntax

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

## Parameter

- `list` — Ein beliebiger, nicht leerer Name, zum Beispiel "loot_skip". Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist nicht der Name des Elements, nicht serial des Containers und nicht der Name von FindList. Optional. Sein Fehlen bedeutet ein allgemeines Zurücksetzen, nicht nur die aktive Liste.

## Rückgabewert

Unit – kein Wert. Verwendung als separate Zeile ohne VAR result = und ohne Prüfung =True. Der Befehl ändert den lokalen Filter; gibt die Anzahl der Elemente nicht zurück und sendet nichts an den Server.

## Verhalten

- ClearIgnoreList("name") entspricht im Ergebnis DeleteIgnoreList("name"). Eine leere Zeichenfolge ist hier nicht zulässig; Zum Deaktivieren ohne Löschen verwenden Sie SelectIgnoreList("").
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

### Löschen Sie den temporären Satz und behalten Sie den Rest bei

```vb
SUB Main()
    # temporary entfernt, keep schließt Roben weiterhin aus. Die reguläre Liste serial wird nicht gelöscht.
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.AddIgnoreList("keep", 0x1F03)
    UO.ClearIgnoreList("temporary")
    UO.SelectIgnoreList("keep")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- temporary entfernt, keep schließt Roben weiterhin aus. Die reguläre Liste serial wird nicht gelöscht.

### Beginnen Sie mit der Suche ohne vorherige Ausnahmen

```vb
SUB Main()
    # Ohne Argumente werden beide Arten von Ausnahmen ausgelöst. Alte Variablen/Arrays werden nicht gelöscht. Der neue FindType regeneriert das Ergebnis.
    UO.ClearIgnoreList()
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item <> "" THEN
        UO.AddObject("fresh_gold", item)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ohne Argumente werden beide Arten von Ausnahmen ausgelöst. Alte Variablen/Arrays werden nicht gelöscht. Der neue FindType regeneriert das Ergebnis.

### Ersetzen Sie den Inhalt eines Sets

```vb
SUB Main()
    # Die alten sorting-Regeln wurden entfernt, bevor neue hinzugefügt wurden: alles Gold und nur die 0x0044-Farbe auf der Robe. Zwischen einzelnen Befehlen kann ein anderes Skript einen Zwischenstatus sehen.
    UO.ClearIgnoreList("sorting")
    UO.AddIgnoreList("sorting", 0x0EED)
    UO.AddIgnoreList("sorting", 0x1F03, 0x0044)
    UO.SelectIgnoreList("sorting")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die alten sorting-Regeln wurden entfernt, bevor neue hinzugefügt wurden: alles Gold und nur die 0x0044-Farbe auf der Robe. Zwischen einzelnen Befehlen kann ein anderes Skript einen Zwischenstatus sehen.

---

[ru](API-UO-ClearIgnoreList) · [en](API-UO-ClearIgnoreList-en) · [uk](API-UO-ClearIgnoreList-uk) · [de](API-UO-ClearIgnoreList-de) · [fr](API-UO-ClearIgnoreList-fr) · [it](API-UO-ClearIgnoreList-it) · [es](API-UO-ClearIgnoreList-es) · [zh-tw](API-UO-ClearIgnoreList-zh-tw) · [ja](API-UO-ClearIgnoreList-ja) · [ko](API-UO-ClearIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

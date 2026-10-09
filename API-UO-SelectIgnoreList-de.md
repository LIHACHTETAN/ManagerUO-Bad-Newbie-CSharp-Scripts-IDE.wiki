# UO.SelectIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schaltet den aktiven benannten Suchfilter um. Es ist sinnvoll, die Ausnahmen zwischen Mining, Sortierung und Targeting zu ändern, ohne die gespeicherten Regeln zu löschen. Dieser Befehl führt nicht die Suche selbst durch.

## Genaue Syntax

```text
UO.SelectIgnoreList(list:Any) -> Unit
```

## Parameter

- `list` — Ein beliebiger, nicht leerer Name, zum Beispiel "loot_skip". Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist nicht der Name des Elements, nicht serial des Containers und nicht der Name von FindList. Hier ist auch eine leere Zeichenfolge zulässig. "": Benannte Regeln deaktivieren.

## Rückgabewert

Unit – kein Wert. Verwendung als separate Zeile ohne VAR result = und ohne Prüfung =True. Der Befehl ändert den lokalen Filter; gibt die Anzahl der Elemente nicht zurück und sendet nichts an den Server.

## Verhalten

- Ein nicht vorhandener Name wählt einen leeren Filter aus. Der verstorbene AddIgnoreList mit diesem Namen wird bei den nächsten Suchvorgängen aktiv. Die regulären Züge Ignore(serial) funktionieren weiterhin, unabhängig von der Wahl.
- Die benannte Liste enthält die Regeln graphic/type + hue, und die reguläre Liste Ignore enthält die spezifischen serial. Dabei handelt es sich um verschiedene Filter: Sie werden kombiniert, wenn die Suche sie unterstützt. Objekte bleiben sichtbar und direkt zugänglich UseObject/MoveItem; Dies ist kein Hide und kein Handlungsverbot.
- Beim Listennamen wird die Groß-/Kleinschreibung nicht beachtet. Randräume werden entfernt. Eine benannte Liste ist aktiv, zunächst default. AddIgnoreList wählt es nicht automatisch aus. SelectIgnoreList("") deaktiviert nur den benannten Filter.
- Die Regeln gelten für neue Suchanfragen, einschließlich der hochgeladenen Elemente, NACHDEM sie hinzugefügt wurden. Das bereits empfangene Array und das vorherige Ergebnis FindCount werden erst bei einer erneuten Suche neu berechnet. Wählen Sie keine Liste mit der Regel -1,-1 aus, es sei denn, Sie möchten alles ausschließen.
- Der Filter berücksichtigt FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx und erweiterte Auswahlen GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, wo es bereitgestellt wird, umgeht sowohl serial als auch type/hue. Die vollständige Aufzählung GetContent/GetEquipment, GetWorldItems() ohne Argumente und die verbale Aufzählung FindMobile(human,near,...) verwenden diese Regeln nicht.
- GetIgnoreList gibt nur explizit hinzugefügtes serial zurück; Die Zeilen der benannten Liste sind in diesem Array nicht enthalten. IgnoreReset löscht den gesamten serial-Filter, IgnoreOff(serial) löscht eine serial-Ausnahme; Die genannten Regeln bleiben erhalten. ClearIgnoreList() ohne Argumente löscht beide Ansichten.
- Der Status gehört zum allgemeinen Status der Client-Profilskripte. Die Änderung wirkt sich auf andere Skripte mit diesem Status aus. Die Einstellungen sind im gespeicherten Snapshot enthalten. Nach der Änderung der Regeln kann ein anderes Skript bereits eine Suche mit dem zuvor erstellten Snapshot durchführen – bei der nächsten Suche wird das Update angezeigt.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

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

### Sortiermodus wechseln

```vb
# Sortiermodus wechseln
#
# Schaltet den aktiven benannten Suchfilter um. Es ist sinnvoll, den Satz von Ausnahmen zwischen Produktionen zu ändern.
# Sortieren und Auswählen eines Ziels, ohne gespeicherte Regeln zu löschen. Die Suche selbst ist es nicht
# führt.
#
# Unit – kein Wert. Verwendung als separate Zeile ohne VAR result = und ohne Prüfung =True.
# Der Befehl ändert den lokalen Filter; gibt die Anzahl der Artikel nicht zurück und sendet nichts
# Server.

SUB Main()
    # SORT und sort sind eine Liste. Die Suche wählt das erste zulässige Rucksackobjekt aus; Namen speichern
    # kann es nicht ertragen.

    UO.AddIgnoreList("sort", 0x0EED)
    UO.SelectIgnoreList("SORT")
    VAR item = UO.FindType(-1, -1, "backpack")
    IF item <> "" THEN
        UO.AddObject("sort_candidate", item)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- SORT und sort sind eine Liste. Die Suche wählt das erste zulässige Rucksackobjekt aus; Durch das Speichern des Namens wird dieser nicht übertragen.

### Deaktivieren Sie die Regeln type und speichern Sie die Sätze selbst

```vb
SUB Main()
    UO.SelectIgnoreList("")
    # Gold ist wieder akzeptabel, solange sein serial nicht separat ignoriert wird.
    VAR gold = UO.FindType(0x0EED, -1, "backpack")
    IF gold <> "" THEN
        UO.AddObject("gold_candidate", gold)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine leere Zeile deaktiviert nur den benannten Filter. Um es später wiederherzustellen, übergeben Sie den eingestellten Namen erneut.

### Bereiten Sie einen Filter vor, nachdem Sie einen Namen ausgewählt haben

```vb
# Bereiten Sie einen Filter vor, nachdem Sie einen Namen ausgewählt haben
#
# Schaltet den aktiven benannten Suchfilter um. Es ist sinnvoll, den Satz von Ausnahmen zwischen Produktionen zu ändern.
# Sortieren und Auswählen eines Ziels, ohne gespeicherte Regeln zu löschen. Die Suche selbst ist es nicht
# führt.
#
# Unit – kein Wert. Verwendung als separate Zeile ohne VAR result = und ohne Prüfung =True.
# Der Befehl ändert den lokalen Filter; gibt die Anzahl der Artikel nicht zurück und sendet nichts
# Server.

SUB Main()
    # Vor dem Hinzufügen der Regel ist later leer. Nach dem Hinzufügen passiert kein Goldstapel den nächsten
    # Suche, auch wenn es gerade erst aufgetaucht ist.

    UO.SelectIgnoreList("later")
    UO.AddIgnoreList("later", 0x0EED)
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item = "" THEN
        UO.Print("Gold is excluded by the selected rule")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Vor dem Hinzufügen der Regel ist later leer. Einmal hinzugefügt, besteht kein Goldstapel die nächste Suche, auch wenn er gerade erst aufgetaucht ist.

---

[ru](API-UO-SelectIgnoreList) · [en](API-UO-SelectIgnoreList-en) · [uk](API-UO-SelectIgnoreList-uk) · [de](API-UO-SelectIgnoreList-de) · [fr](API-UO-SelectIgnoreList-fr) · [it](API-UO-SelectIgnoreList-it) · [es](API-UO-SelectIgnoreList-es) · [zh-tw](API-UO-SelectIgnoreList-zh-tw) · [ja](API-UO-SelectIgnoreList-ja) · [ko](API-UO-SelectIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

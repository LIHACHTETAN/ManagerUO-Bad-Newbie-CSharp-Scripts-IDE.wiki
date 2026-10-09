# UO.DeleteIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt den gesamten benannten Filter oder ausgewählte Regeln darin. Verwenden Sie diese Option, wenn ein bestimmtes type oder hue wieder in die Suche aufgenommen werden muss, während andere Ausschlüsse beibehalten werden sollen.

## Genaue Syntax

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Parameter

- `list` — Ein beliebiger, nicht leerer Name, zum Beispiel "loot_skip". Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist nicht der Name des Elements, nicht serial des Containers und nicht der Name von FindList.
- `type` — Graphic/type Artikel oder body mobile. Zum Beispiel ist 0x0EED Gold, 0x0191 ist ein weiblicher menschlicher Körper. Zahl oder numerische Zeichenfolge ("0x0EED", "3821"); -1/anderes Negativ/0xFFFF – beliebig type. Werte größer als 65535 sind nicht zulässig. Fügen Sie für mehrere type mehrere Regeln hinzu. Wenn nicht übertragen, löschen Sie die gesamte Liste; wenn ohne color übertragen - alle Regeln dieses speziellen type.
- `color` — Hue: 0 – nur unlackiert, 0x0044 – Beispiel für eine exakte Farbe; negativ oder 0xFFFF - beliebig. Werte größer als 65535 sind nicht zulässig. In Add ist der Standardwert -1. Type und hue innerhalb einer Regel werden durch eine UND-Bedingung verbunden; andere Regeln - ODER. Legt beim Löschen die genaue Regelmaske fest; -1 entfernt die Regel „jede Farbe“ und nicht alle einzelnen Farben.

## Rückgabewert

Unit – kein Wert. Verwendung als separate Zeile ohne VAR result = und ohne Prüfung =True. Der Befehl ändert den lokalen Filter; gibt die Anzahl der Elemente nicht zurück und sendet nichts an den Server.

## Verhalten

- Die Zahl 3821 und die Zeichenfolge "0x0EED" bezeichnen einen type. Das Löschen einer nicht vorhandenen Regel ändert nichts. Der Name der ausgewählten Liste bleibt auch dann erhalten, wenn die Liste selbst gelöscht wird; es wird leer.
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

### Gesamten Satz löschen

```vb
SUB Main()
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.SelectIgnoreList("temporary")
    UO.DeleteIgnoreList("temporary")
    VAR gold = UO.FindType(0x0EED, -1, "ground")
    # Nun hängt das Ergebnis von der Welt und den üblichen serial-Ausnahmen ab.
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nur temporary wird gelöscht. Andere Listen und Ignore(serial) bleiben erhalten.

### Alle Einfärbungen eines type zulassen

```vb
SUB Main()
    # Beide Robenregeln wurden entfernt, aber die Goldregel bleibt bestehen. Eine allgemeine Regel -1,type-any eines anderen Typs wird, wenn sie hinzugefügt wird, selbst nicht gelöscht.
    UO.AddIgnoreList("sort", 0x1F03, 0)
    UO.AddIgnoreList("sort", 0x1F03, 0x0044)
    UO.AddIgnoreList("sort", 0x0EED)
    UO.DeleteIgnoreList("sort", 0x1F03)
    UO.SelectIgnoreList("sort")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beide Robenregeln wurden entfernt, aber die Goldregel bleibt bestehen. Eine allgemeine Regel -1,type-any eines anderen Typs wird, wenn sie hinzugefügt wird, selbst nicht gelöscht.

### Entfernen Sie nur die genaue Farbregel

```vb
SUB Main()
    # 68 = 0x0044: Die Zahlenformen sind gleich. Ungefärbte Roben bleiben ausgeschlossen. Wenn für diesen type auch eine Regel mit hue=-1 existiert, wird die Farbe 68 weiterhin ausgeschlossen.
    UO.AddIgnoreList("robes", 0x1F03, 0)
    UO.AddIgnoreList("robes", 0x1F03, 0x0044)
    UO.DeleteIgnoreList("robes", "0x1F03", 68)
    UO.SelectIgnoreList("robes")
    VAR robe = UO.FindType(0x1F03, 0x0044, "backpack")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 68 = 0x0044: Die Zahlenformen sind gleich. Ungefärbte Roben bleiben ausgeschlossen. Wenn für diesen type auch eine Regel mit hue=-1 existiert, wird die Farbe 68 weiterhin ausgeschlossen.

---

[ru](API-UO-DeleteIgnoreList) · [en](API-UO-DeleteIgnoreList-en) · [uk](API-UO-DeleteIgnoreList-uk) · [de](API-UO-DeleteIgnoreList-de) · [fr](API-UO-DeleteIgnoreList-fr) · [it](API-UO-DeleteIgnoreList-it) · [es](API-UO-DeleteIgnoreList-es) · [zh-tw](API-UO-DeleteIgnoreList-zh-tw) · [ja](API-UO-DeleteIgnoreList-ja) · [ko](API-UO-DeleteIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

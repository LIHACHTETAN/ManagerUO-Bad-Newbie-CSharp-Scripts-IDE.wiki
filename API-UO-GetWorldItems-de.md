# UO.GetWorldItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt ein Array ID von Weltelementen oder dem ausgewählten Container zurück.

## Genaue Syntax

```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

## Parameter

- `type` — Das erste Argument der gefilterten Form: graphic/type, -1 oder 0xFFFF – beliebig. Das ist nicht serial. Ohne alle Argumente wird ein separates Formular ohne Filterung verwendet.
- `color` — Hue; Standard -1, jede Farbe. 0xFFFF akzeptiert auch alle hue.
- `distance` — Radius in Zellen gemäß X/Y. Ein negativer Wert oder Abwesenheit verwenden FindDistance; 0 bedeutet dieselbe Zelle. Bei einem Container wird der Abstand zum Container überprüft, nicht sein interner X/Y.
- `container` — Der Standardwert ist Erde. ground, numerisch 0/1 und ihre Zeichenfolgen – Masse. backpack, my und numerischer -1 sind der direkte Inhalt des Rucksacks. Serial/hex-String/Alias ​​des Containers – sein direkter Inhalt; self wählt Elemente aus, deren übergeordnetes Element ein Zeichen ist. Ein unbekannter Name und ein fehlender Rucksack ergeben ein leeres Array, kein Land.
- `nearest` — Der Standardwert ist FALSE. TRUE sortiert nach Entfernung, dann nach numerischem serial. Für einen Container ist der Abstand für alle Ergebnisse gleich.
- `maxZ` — Zulässiger Höhenunterschied relativ zu self. Ein negativer Wert oder Abwesenheit verwenden FindVertical; 0 erfordert die gleiche Höhe. Bei einem Container wird die Höhe des Containers selbst gemessen.

## Rückgabewert

Array<Integer> – serial/ID-Elemente, nicht type, Koordinaten oder Amount. Leeres Array ohne Übereinstimmungen. GetWorldItems() gibt alle geladenen Elemente außerhalb von Containern ohne Ignore/range/height zurück; GetWorldItems(type,...) verwendet die aufgeführten Filter und Ignore. NPC/Player sind in keiner Form enthalten.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen.
- Das Bild FindItem/FindCount/GetFoundItems ändert sich nicht. Das Team öffnet den Container nicht und geht nicht durch die beiliegenden Beutel.
- Zum Deaktivieren von Einschränkungen reicht -1 nicht aus: Es handelt sich um eine Auswahl der aktuellen Einstellung, nicht um einen unendlichen Radius. Geben Sie das gewünschte nicht-negative distance/maxZ an oder verwenden Sie die Form ohne Argumente für alle geladenen Landelemente.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Gibt ein Array ID von Weltelementen oder dem ausgewählten Container zurück.

Eingetragene Formulare:
```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.

Getestetes Fragment C#:
```csharp
case "getworlditems":
                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. RegisterCompactSearchApi

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen.

Getestetes Fragment C#:
```csharp
                string[] names = { "type", "color", "distance", "container", "nearest", "maxZ" };
                targetMetadata.Add(new NativeSubrutineDefinition("UO.GetWorldItems", capturedArity,
                    values => CompactGetWorldItems(values), names.Take(capturedArity).ToArray(), null));
            }

```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `RegisterCompactSearchApi`.

#### 3. GetWorldItems

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Bild FindItem/FindCount/GetFoundItems ändert sich nicht. Das Team öffnet den Container nicht und geht nicht durch die beiliegenden Beutel.

Getestetes Fragment C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetWorldItems`.

#### 4. GetFindVertical

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Zum Deaktivieren von Einschränkungen reicht -1 nicht aus: Es handelt sich um eine Auswahl der aktuellen Einstellung, nicht um einen unendlichen Radius. Geben Sie das gewünschte nicht-negative distance/maxZ an oder verwenden Sie die Form ohne Argumente für alle geladenen Landelemente.

Getestetes Fragment C#:
```csharp
public int GetFindVertical() => State.FindVertical;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetFindVertical`.

Array<Integer> – serial/ID-Elemente, nicht type, Koordinaten oder Amount. Leeres Array ohne Übereinstimmungen. GetWorldItems() gibt alle geladenen Elemente außerhalb von Containern ohne Ignore/range/height zurück; GetWorldItems(type,...) verwendet die aufgeführten Filter und Ignore. NPC/Player sind in keiner Form enthalten.


## Beispiele

### Zählen Sie alle geladenen Landgegenstände

```vb
# Zählen Sie alle geladenen Landgegenstände
#
# Gibt ein Array ID von Weltelementen oder dem ausgewählten Container zurück.
#
# Array<Integer> – serial/ID-Elemente, nicht type, Koordinaten oder Amount. Leeres Array ohne
# Zufälle. GetWorldItems() gibt alle geladenen Elemente außerhalb von Containern ohne zurück
# Ignore/Reichweite/Höhe; GetWorldItems(type,...) verwendet die aufgelisteten Filter und Ignore.
# NPC/players sind in keiner Form enthalten.

SUB Main()
    # Keine Parameter: Sonderform ohne Filter.
    # Das Ergebnis betrifft nicht alle Karten- oder Serverelemente. Ignore gilt hier nicht.

    VAR items = UO.GetWorldItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Keine Parameter: Sonderform ohne Filter.
- Das Ergebnis betrifft nicht alle Karten- oder Serverelemente. Ignore gilt hier nicht.

### Finden Sie den nächstgelegenen Stapel der gewünschten Art und Farbe

```vb
# Finden Sie den nächstgelegenen Stapel der gewünschten Art und Farbe
#
# Gibt ein Array ID von Weltelementen oder dem ausgewählten Container zurück.
#
# Array<Integer> – serial/ID-Elemente, nicht type, Koordinaten oder Amount. Leeres Array ohne
# Zufälle. GetWorldItems() gibt alle geladenen Elemente außerhalb von Containern ohne zurück
# Ignore/Reichweite/Höhe; GetWorldItems(type,...) verwendet die aufgelisteten Filter und Ignore.
# NPC/players sind in keiner Form enthalten.

SUB Main()
    # type=0x0EED – Gold, color=-1 – beliebig; distance=5, container=ground, nearest=TRUE, maxZ=3.
    # Der erste Eintrag ist das am besten passende, nicht ignorierbare Element. Die Entfernung überprüft keine Wände oder
    # Verfügbarkeit des Transfers.

    VAR items = UO.GetWorldItems(0x0EED, -1, 5, 'ground', TRUE, 3)
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print('Nearest ID: 0x' + Hex(item))
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- type=0x0EED – Gold, color=-1 – beliebig; distance=5, container=ground, nearest=TRUE, maxZ=3.
- Der erste Eintrag ist das am besten passende, nicht ignorierbare Element. Der Abstand überprüft weder Wände noch die Zugänglichkeit.

### Berechnen Sie den direkten Inhalt des Rucksacks

```vb
# Berechnen Sie den direkten Inhalt des Rucksacks
#
# Gibt ein Array ID von Weltelementen oder dem ausgewählten Container zurück.
#
# Array<Integer> – serial/ID-Elemente, nicht type, Koordinaten oder Amount. Leeres Array ohne
# Zufälle. GetWorldItems() gibt alle geladenen Elemente außerhalb von Containern ohne zurück
# Ignore/Reichweite/Höhe; GetWorldItems(type,...) verwendet die aufgelisteten Filter und Ignore.
# NPC/players sind in keiner Form enthalten.

SUB Main()
    # Beliebig type/color; my wählt einen Rucksack. Der Abstand 20 und die Differenz Z 255 beziehen sich auf den Container.
    # FALSE behält die ursprüngliche Reihenfolge bei.
    # Gezählt werden die geraden Linien items, nicht die in den Stapeln oder der Inhalt der ineinander geschachtelten Beutel. Ohne Rucksack
    # gibt leer Array zurück.

    VAR items = UO.GetWorldItems(-1, -1, 20, 'my', FALSE, 255)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beliebig type/color; my wählt einen Rucksack. Der Abstand 20 und die Differenz Z 255 beziehen sich auf den Container. FALSE behält die ursprüngliche Reihenfolge bei.
- Gezählt werden die geraden Linien items, nicht die in den Stapeln oder der Inhalt der ineinander geschachtelten Beutel. Ohne Rucksack wird der leere Array zurückgegeben.

---

[ru](API-UO-GetWorldItems) · [en](API-UO-GetWorldItems-en) · [uk](API-UO-GetWorldItems-uk) · [de](API-UO-GetWorldItems-de) · [fr](API-UO-GetWorldItems-fr) · [it](API-UO-GetWorldItems-it) · [es](API-UO-GetWorldItems-es) · [zh-tw](API-UO-GetWorldItems-zh-tw) · [ja](API-UO-GetWorldItems-ja) · [ko](API-UO-GetWorldItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

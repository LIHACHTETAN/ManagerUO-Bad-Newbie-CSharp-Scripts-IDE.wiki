# UO.FindType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden. Sie können nach Typ, Farbe, Behälter, Entfernung und zusätzlichen Filtern suchen. Das Ergebnis ist hex-String serial des ausgewählten Objekts; Eine leere Zeichenfolge bedeutet keine Übereinstimmung. Das Team selbst öffnet keine Container, hebt keinen Gegenstand auf und greift das gefundene Ziel nicht an.

## Genaue Syntax

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
```

## Parameter

- `type` — Ein graphic eines Elements oder body eines Zeichens: eine Ganzzahl oder eine numerische Zeichenfolge. 0x0EED - Gold; 0x0190 (400) – menschlich männlich; 0x0191 (401) – weiblicher Mensch. Ein type 0x0190 beinhaltet nicht 0x0191. Für eine Liste von Zeichen beider Geschlechter verwenden Sie GetMobiles mit body="0x0190|0x0191"; Die Maske wird nicht an dieses einzelne Argument FindType übergeben. Ein negativer Wert oder 0xFFFF entfernt den Typfilter.
- `color` — Hue/color: Ganzzahl oder Zahlenzeichenfolge. -1 oder 0xFFFF bedeutet jede Farbe; 0 – speziell hue 0. Merkmal des Zwei-Argument-Formulars: Die Zeilen "ground", "backpack", "my" an zweiter Stelle wählen den Suchbereich anstelle der Farbe aus. "my" ermöglicht die Umgehung beladener Untercontainer.
- `container` — Suchbereich: "ground" – die Welt, "backpack" – die oberste Ebene Ihres Rucksacks, "my" – ein Rucksack mit beladenen Unterbehältern in Kurzform; Sie können auch serial des Containers oder den Namen des gespeicherten Objekts übergeben. Container öffnen sich nicht automatisch. Die erweiterten Formen 7–14 der Argumente iterieren direkt über den Inhalt des angegebenen Containers und verfügen nicht über das Flag recursive.
- `range` — Das vierte Argument der Vier-Argument-Form: Abstand in Zellen. Ein negativer Wert verwendet die allgemeine FindDistance-Einstellung; 0 hinterlässt nur Übereinstimmungen in derselben Zelle. Für einen Artikel in einem Container wird die Position des Containers in der Welt berücksichtigt.
- `distance` — Abstand in Zellen an der Position 4 in Form von fünf Argumenten. -1 verwendet FindDistance; Die Zahl 0 und höher legt einen expliziten Grenzwert fest. Dies ist der Suchradius, nicht die Länge der Route.
- `recursive` — NUR das fünfte Argument der Form von fünf Argumenten: 1/TRUE – sucht auch in geladenen Untercontainern, 0/FALSE – nur die oberste Ebene. Das ist nicht notoriety. Durch den Wechsel zur Form mit sechs Argumenten ändert sich die Bedeutung der Position 5.
- `notoriety` — Positionieren Sie 5 in den Argumentformen 6–14. Ruf des Charakters: 0 unknown, 1 innocent, 2 ally, 3 attackable, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable. Sie können eine Zahl, eine Zeichenfolge "3|6" oder ein Array von Werten übergeben. -1, 0xFFFF oder "any" deaktiviert den Filter. Wenn der Filter aktiv ist, werden Artikel ausgeschlossen: Sie haben kein notoriety.
- `nearest` — Position 6: 1/TRUE – wählen Sie das am besten geeignete Zeichen und in der erweiterten Form 7–14 – den am nächsten kommenden Kandidaten eines beliebigen zulässigen Typs; Wenn der Abstand gleich ist, wird serial verwendet. 0/FALSE behält die Suchreihenfolge bei. Im Formular mit sechs Argumenten wird bei der Suche nach Artikeln die normale Artikelsuchreihenfolge verwendet.
- `maxZ` — Position 7: Maximaler absoluter Höhenunterschied von Z mit eigenem Charakter. 0 – die gleiche Höhe; -1 übernimmt FindVertical. Bei Gegenständen innerhalb eines Containers wird die Höhe des Containers überprüft. Dies ist keine Etagennummer.
- `mobileOnly` — Position 8: 1/TRUE – nur Charaktere und Mobs belassen; 0/FALSE – auch Artikel zulassen. Wenn es kein Argument gibt, FALSE.
- `itemOnly` — Position 9: 1/TRUE – nur Artikel belassen; 0/FALSE – auch Zeichen zulassen. Falls fehlend, FALSE. Gleichzeitiges mobileOnly=TRUE und itemOnly=TRUE ergeben ein leeres Ergebnis.
- `includeIgnored` — Position 10: 1/TRUE – Objekte von IgnoreList zulassen; 0/FALSE – schließen Sie sie aus. Standard FALSE. Der Befehl IgnoreList selbst ändert sich nicht.
- `includeSelf` — Position 11: 1/TRUE – erlauben Sie Ihren eigenen Charakter unter den mobile-Kandidaten; 0/FALSE – löschen. Standard FALSE. Betrifft keine Gegenstände.
- `aliveOnly` — Position 12: 1/TRUE – tote Zeichen ausschließen; 0/FALSE – beide Zustände zulassen. Standard FALSE. Dieser Filter prüft nicht den Zustand des Elements.
- `visibleOnly` — Position 13: 1/TRUE – erfordert eine positive Prüfung von IsVisible; 0/FALSE – nicht verwenden. Standard FALSE. Der Befehl funktioniert weiterhin nur mit Objekten, die dem Client bekannt sind.
- `nameMask` — Position 14: Textteil des Namens, Groß- und Kleinschreibung wird nicht beachtet. Die Zeichenfolge "orc|troll" ermöglicht eine der beiden Übereinstimmungen; Trennzeichen können auch Kommas und Semikolons sein. Eine leere Zeichenfolge, "any" oder "-1", entfernt den Filter. Dies ist eine Teilzeichenfolgensuche, kein regulärer Ausdruck oder eine Maske mit *. Fehlt das Argument, ist der Filter deaktiviert.

## Rückgabewert

String: zum Beispiel "0x40001234". Wenn nichts gefunden wird - "". Überprüfen Sie das Ergebnis, indem Sie es mit einer leeren Zeichenfolge vergleichen. Verwechseln Sie es nicht mit der Anzahl der gefundenen Objekte oder der Anzahl der Schritte zu ihnen.

## Verhalten

- Es gibt Formulare mit den Argumenten 1–14, aber dies ist keine lange Signatur mit willkürlich übersprungenen Parametern. Wählen Sie die genaue Syntaxzeile aus; Argumente werden positionell übergeben.
- Die Formulare 1–5 verwenden die normale Suche und aktualisieren die FindItem/FindCount/Ergebnisliste. Verwenden Sie für die Formulare 6–14 die zurückgegebene Zeichenfolge direkt: Die Zeichenfilterung erfolgt auf separate Weise und verspricht nicht, diese gemeinsamen Werte zu aktualisieren.
- Bei Kurzformen erfolgt die Suche standardmäßig in der Welt, beliebiger Farbe, Distanz FindDistance, ohne Rekursion. Die Linie "my" ist eine spezielle Kurzform für einen Rucksack mit Unterbehältern.
- Das Formular mit sechs Argumenten sucht zunächst nach einem passenden Zeichen; Ohne den notoriety-Filter und ein passendes Zeichen ist die Suche nach Objekten möglich. Die Formulare 7–14 kombinieren zulässige Kandidaten und wenden zusätzliche Filter an.
- Besonders wichtig ist der Wechsel von fünf auf sechs Argumente: Aus recursive wird notoriety und aus nearest das sechste Argument. Der Wert 1 an Position 5 bedeutet dann innocent, keine rekursive Durchquerung.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. FindType

Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden. Sie können nach Typ, Farbe, Behälter, Entfernung und zusätzlichen Filtern suchen. Das Ergebnis ist hex-String serial des ausgewählten Objekts; Eine leere Zeichenfolge bedeutet keine Übereinstimmung. Das Team selbst öffnet keine Container, hebt keinen Gegenstand auf und greift das gefundene Ziel nicht an. Es gibt Formulare mit 1–14-Argumenten, aber dies ist keine lange Signatur mit zufällig übersprungenen Parametern. Wählen Sie die genaue Syntaxzeile aus; Argumente werden positionell übergeben. Die Formulare 1–5 verwenden die normale Suche und aktualisieren die FindItem/FindCount/Ergebnisliste. Verwenden Sie für die Formulare 6–14 die zurückgegebene Zeichenfolge direkt: Die Zeichenfilterung erfolgt auf separate Weise und verspricht nicht, diese gemeinsamen Werte zu aktualisieren. Bei Kurzformen erfolgt die Suche standardmäßig in der Welt, beliebiger Farbe, Distanz FindDistance, ohne Rekursion. Die Linie "my" ist eine spezielle Kurzform für einen Rucksack mit Unterbehältern. Das Formular mit sechs Argumenten sucht zunächst nach einem passenden Zeichen; Ohne den notoriety-Filter und ein passendes Zeichen ist die Suche nach Objekten möglich. Die Formulare 7–14 kombinieren zulässige Kandidaten und wenden zusätzliche Filter an. Besonders wichtig ist die Änderung der Anzahl der Argumente von fünf auf sechs: recursive wird durch notoriety ersetzt und nearest wird zum sechsten Argument. Der Wert 1 an Position 5 bedeutet dann innocent, keine rekursive Durchquerung.

```csharp
public string FindType(InjectionValue type)
            => FindType(ResolveType(type));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 2. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string FindType(int type)
            => FindType(type, -1, -1);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 3. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string FindType(InjectionValue type, InjectionValue color)
        {
            if (color.Kind == InjectionValueKind.String
                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))
            {
                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 4. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `FindType` aufgerufen.

```csharp
return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }

        private void RegisterCompactSearchApi(Metadata targetMetadata)
        {
            RegisterClassMaskApi(targetMetadata);
            // FindNotoriety(type, notoriety [, distance [, nearest [, maxZ [, color [, container]]]]])
            for (int arity = 2; arity <= 7; arity++)
            {
                int capturedArity = arity;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 5. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 6. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 7. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 8. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 9. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `FindType` aufgerufen.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 10. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `FindType` aufgerufen.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 11. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 12. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `FindType` aufgerufen.

```csharp
public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindType`.

#### 13. Register

Die `Register`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 14. Register

Die `Register`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 15. Register

Die `Register`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 16. Register

Die `Register`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
            // for Stealth compatibility calls (FindTypeEx/CountEx/etc.).
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 17. Register

Die `Register`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
            // notoriety/nearest search remains available in the six-argument overload.
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 5, values =>
                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4])),
                new[] { "type", "color", "container", "distance", "recursive" },
                CompactRoute("FindType", new[] { "type", "color", "container", "distance", "recursive" }, 5,
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 18. Register

Die `Register`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
                InjectionValueKind.String));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 6, values =>
                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5]),
                new[] { "type", "color", "container", "distance", "notoriety", "nearest" },
                CompactRoute("CompactFindType", new[] { "type", "color", "container", "distance", "notoriety", "nearest" }, 6,
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 19. Register

Die `Register`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
                string[] names = { "type", "color", "container", "distance", "notoriety", "nearest", "maxZ", "mobileOnly", "itemOnly", "includeIgnored", "includeSelf", "aliveOnly", "visibleOnly", "nameMask" };
                metadata.Add(new NativeSubrutineDefinition("UO.FindType", capturedArity,
                    values => CompactFindTypeExtended(values), names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactFindTypeExtended", names, capturedArity,
                        "BRIDGE CONTRACT -> IApiBridge.GetMobiles",
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 20. FindType

Die `FindType`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `IgnoreTypeLists`, `SelectedIgnoreList` wird gelesen oder geändert.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `FindType`.

Ergebnis des externen Befehls: String: zum Beispiel "0x40001234". Wenn nichts gefunden wird - "". Überprüfen Sie das Ergebnis, indem Sie es mit einer leeren Zeichenfolge vergleichen. Verwechseln Sie es nicht mit der Anzahl der gefundenen Objekte oder der Anzahl der Schritte zu ihnen.


## Beispiele

### Finden Sie Gold in der obersten Ebene des Rucksacks und verarbeiten Sie das fehlende Ergebnis

```vb
# Finden Sie Gold in der obersten Ebene des Rucksacks und verarbeiten Sie das fehlende Ergebnis
#
# Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden. Sie
# können nach Typ, Farbe, Behälter, Entfernung und zusätzlichen Filtern suchen. Das Ergebnis ist
# hex-String serial des ausgewählten Objekts; Eine leere Zeichenfolge bedeutet keine
# Übereinstimmung. Das Team selbst öffnet keine Container, hebt keinen Gegenstand auf und greift
# das gefundene Ziel nicht an.
#
# String: zum Beispiel "0x40001234". Wenn nichts gefunden wird - "". Überprüfen Sie das
# Ergebnis, indem Sie es mit einer leeren Zeichenfolge vergleichen. Verwechseln Sie es nicht mit
# der Anzahl der gefundenen Objekte oder der Anzahl der Schritte zu ihnen.

SUB Main()
    # 1: type=0x0EED – auf der Suche nach Gold.
    # 2: color=-1 – beliebig hue.
    # 3: container="backpack" – nur der direkte Inhalt Ihres Rucksacks.
    # gold empfängt die Zeichenfolge serial. Die Prüfung gold="" trennt das Fehlen eines Objekts vom
    # gefundenen Objekt. Info(gold) zeigt Informationen an; Das Gold bewegt sich nicht.

    # 1: type=0x0EED – auf der Suche nach Gold.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold = '' THEN
        UO.Print('Gold was not found in the loaded backpack')
    ELSE
        UO.Print('Gold serial: ' + gold)
        UO.Info(gold)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1: type=0x0EED – auf der Suche nach Gold.
- 2: color=-1 – beliebig hue.
- 3: container="backpack" – nur der direkte Inhalt Ihres Rucksacks.
- gold empfängt die Zeichenfolge serial. Die Prüfung gold="" trennt das Fehlen eines Objekts vom gefundenen Objekt. Info(gold) zeigt Informationen an; Das Gold bewegt sich nicht.

### Suchen Sie rekursiv nach einem Artikel in beladenen Rucksacktaschen

```vb
# Suchen Sie rekursiv nach einem Artikel in beladenen Rucksacktaschen
#
# Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden. Sie
# können nach Typ, Farbe, Behälter, Entfernung und zusätzlichen Filtern suchen. Das Ergebnis ist
# hex-String serial des ausgewählten Objekts; Eine leere Zeichenfolge bedeutet keine
# Übereinstimmung. Das Team selbst öffnet keine Container, hebt keinen Gegenstand auf und greift
# das gefundene Ziel nicht an.
#
# String: zum Beispiel "0x40001234". Wenn nichts gefunden wird - "". Überprüfen Sie das
# Ergebnis, indem Sie es mit einer leeren Zeichenfolge vergleichen. Verwechseln Sie es nicht mit
# der Anzahl der gefundenen Objekte oder der Anzahl der Schritte zu ihnen.

SUB Main()
    # 1: wantedType enthält graphic 0x0EED.
    # 2: -1 entfernt den Farbfilter.
    # 3: "backpack" wählt den Root-Container aus.
    # 4: -1 verwendet den aktuellen FindDistance.
    # 5: recursive=1 ermöglicht die Durchquerung von Subcontainern; Dies ist eine Form mit fünf
    # Argumenten. Der Inhalt einer geschlossenen Tasche, die der Server noch nicht gesendet hat,
    # wird auf diese Weise nicht geladen.
    # AddObject speichert das gefundene serial erst nach Überprüfung des Ergebnisses unter dem Namen
    # found_gold.

    # 1: wantedType enthält graphic 0x0EED.
    VAR wantedType = 0x0EED
    VAR recursive = 1
    VAR found = UO.FindType(wantedType, -1, 'backpack', -1, recursive)
    IF found <> '' THEN
        UO.AddObject('found_gold', found)
        UO.Print('Saved object: ' + found)
    ELSE
        UO.Print('No matching item in loaded containers')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1: wantedType enthält graphic 0x0EED.
- 2: -1 entfernt den Farbfilter.
- 3: "backpack" wählt den Root-Container aus.
- 4: -1 verwendet den aktuellen FindDistance.
- 5: recursive=1 ermöglicht die Durchquerung von Subcontainern; Dies ist eine Form mit fünf Argumenten. Der Inhalt einer geschlossenen Tasche, die der Server noch nicht gesendet hat, wird auf diese Weise nicht geladen.
- AddObject speichert das gefundene serial erst nach Überprüfung des Ergebnisses unter dem Namen found_gold.

### Finden Sie den nächstgelegenen Charakter mit einem von zwei Rufen

```vb
# Finden Sie den nächstgelegenen Charakter mit einem von zwei Rufen
#
# Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden. Sie
# können nach Typ, Farbe, Behälter, Entfernung und zusätzlichen Filtern suchen. Das Ergebnis ist
# hex-String serial des ausgewählten Objekts; Eine leere Zeichenfolge bedeutet keine
# Übereinstimmung. Das Team selbst öffnet keine Container, hebt keinen Gegenstand auf und greift
# das gefundene Ziel nicht an.
#
# String: zum Beispiel "0x40001234". Wenn nichts gefunden wird - "". Überprüfen Sie das
# Ergebnis, indem Sie es mit einer leeren Zeichenfolge vergleichen. Verwechseln Sie es nicht mit
# der Anzahl der gefundenen Objekte oder der Anzahl der Schritte zu ihnen.

SUB Main()
    # 1: body=-1 erlaubt jedes body.
    # 2: color=-1 erlaubt jede Farbe.
    # 3: "ground" bedeutet geladene Weltobjekte.
    # 4: radius=10 begrenzt den Abstand auf zehn Zellen.
    # 5: reputation="3|6" - attackable oder murderer. Das ist notoriety, nicht recursive.
    # 6: nearest=1 fordert Sie auf, das nächstgelegene auszuwählen. Der Reputationsfilter schließt
    # Elemente aus. Das Beispiel zeigt nur Informationen an und greift das Ziel nicht an.

    # 1: body=-1 erlaubt jedes body.
    VAR body = -1
    VAR radius = 10
    VAR reputation = '3|6'
    VAR nearest = 1
    VAR found = UO.FindType(body, -1, 'ground', radius, reputation, nearest)
    IF found <> '' THEN
        UO.Print('Matching mobile: ' + found)
        UO.Info(found)
    ELSE
        UO.Print('No matching mobile within the radius')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1: body=-1 erlaubt jedes body.
- 2: color=-1 erlaubt jede Farbe.
- 3: "ground" bedeutet geladene Weltobjekte.
- 4: radius=10 begrenzt den Abstand auf zehn Zellen.
- 5: reputation="3|6" - attackable oder murderer. Das ist notoriety, nicht recursive.
- 6: nearest=1 fordert Sie auf, das nächstgelegene auszuwählen. Der Reputationsfilter schließt Elemente aus. Das Beispiel zeigt nur Informationen an und greift das Ziel nicht an.

### Alle vierzehn Parameter: ein lebendiger, sichtbarer Mob mit einem passenden Namen

```vb
# Alle vierzehn Parameter: ein lebendiger, sichtbarer Mob mit einem passenden Namen
#
# Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden. Sie
# können nach Typ, Farbe, Behälter, Entfernung und zusätzlichen Filtern suchen. Das Ergebnis ist
# hex-String serial des ausgewählten Objekts; Eine leere Zeichenfolge bedeutet keine
# Übereinstimmung. Das Team selbst öffnet keine Container, hebt keinen Gegenstand auf und greift
# das gefundene Ziel nicht an.
#
# String: zum Beispiel "0x40001234". Wenn nichts gefunden wird - "". Überprüfen Sie das
# Ergebnis, indem Sie es mit einer leeren Zeichenfolge vergleichen. Verwechseln Sie es nicht mit
# der Anzahl der gefundenen Objekte oder der Anzahl der Schritte zu ihnen.

SUB Main()
    # 1 body=-1 und 2 hue=-1 beschränken den Typ und die Farbe nicht.
    # 3 scope="ground" – Suche in der Welt; 4 radius=5 – nicht weiter als fünf Zellen.
    # 5 reputation=-1 erlaubt jedes notoriety; 6 nearest=1 wählt den nächstgelegenen aus.
    # 7 maxZ=16 ermöglicht einen absoluten Höhenunterschied von bis zu 16-Einheiten.
    # 8 mobileOnly=1 schließt Elemente aus; 9 itemOnly=0 verbietet keine Mobs.
    # 10 includeIgnored=0 behält die Wirkung von IgnoreList bei.
    # 11 includeSelf=0 schließt seinen Charakter aus.
    # 12 aliveOnly=1 und 13 visibleOnly=1 lassen sichtbare Kandidaten am Leben.
    # 14 names="orc|troll" erfordert die Teilzeichenfolge orc oder troll in einem Namen, der dem
    # Client bereits bekannt ist. Alle Filter müssen gleichzeitig ausgeführt werden.

    # 1 body=-1 und 2 hue=-1 beschränken den Typ und die Farbe nicht.
    VAR body = -1
    VAR hue = -1
    VAR scope = 'ground'
    VAR radius = 5
    VAR reputation = -1
    VAR nearest = 1
    VAR maxZ = 16
    VAR mobileOnly = 1
    VAR itemOnly = 0
    VAR includeIgnored = 0
    VAR includeSelf = 0
    VAR aliveOnly = 1
    VAR visibleOnly = 1
    VAR names = 'orc|troll'
    VAR found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names)
    IF found = '' THEN
        UO.Print('No loaded mobile satisfies every filter')
    ELSE
        UO.Print('Selected serial: ' + found)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1 body=-1 und 2 hue=-1 beschränken den Typ und die Farbe nicht.
- 3 scope="ground" – Suche in der Welt; 4 radius=5 – nicht weiter als fünf Zellen.
- 5 reputation=-1 erlaubt jedes notoriety; 6 nearest=1 wählt den nächstgelegenen aus.
- 7 maxZ=16 ermöglicht einen absoluten Höhenunterschied von bis zu 16-Einheiten.
- 8 mobileOnly=1 schließt Elemente aus; 9 itemOnly=0 verbietet keine Mobs.
- 10 includeIgnored=0 behält die Wirkung von IgnoreList bei.
- 11 includeSelf=0 schließt seinen Charakter aus.
- 12 aliveOnly=1 und 13 visibleOnly=1 lassen sichtbare Kandidaten am Leben.
- 14 names="orc|troll" erfordert die Teilzeichenfolge orc oder troll in einem Namen, der dem Client bereits bekannt ist. Alle Filter müssen gleichzeitig ausgeführt werden.

### Kurzform der Rucksacksuche

```vb
# Kurzform der Rucksacksuche
#
# Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden. Sie
# können nach Typ, Farbe, Behälter, Entfernung und zusätzlichen Filtern suchen. Das Ergebnis ist
# hex-String serial des ausgewählten Objekts; Eine leere Zeichenfolge bedeutet keine
# Übereinstimmung. Das Team selbst öffnet keine Container, hebt keinen Gegenstand auf und greift
# das gefundene Ziel nicht an.
#
# String: zum Beispiel "0x40001234". Wenn nichts gefunden wird - "". Überprüfen Sie das
# Ergebnis, indem Sie es mit einer leeren Zeichenfolge vergleichen. Verwechseln Sie es nicht mit
# der Anzahl der gefundenen Objekte oder der Anzahl der Schritte zu ihnen.

SUB Main()
    # 1 wantedType=0x0EED - Gold.
    # 2 "my" ist eine spezielle Zeichenfolge mit zwei Argumenten: Wählt einen Rucksack aus,
    # ermöglicht Rekursion und jede Farbe. Hier ist das zweite Argument nicht hue.
    # Übergeben Sie für die oberste Ebene "backpack" anstelle von "my". für die Welt - "ground". Die
    # Zahl an zweiter Stelle hingegen ist ein Farbfilter.

    # 1 wantedType=0x0EED - Gold.
    VAR wantedType = 0x0EED
    VAR found = UO.FindType(wantedType, 'my')
    IF found <> '' THEN
        UO.Print('Found in backpack or a loaded subcontainer: ' + found)
    ELSE
        UO.Print('Nothing found')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1 wantedType=0x0EED - Gold.
- 2 "my" ist eine spezielle Zeichenfolge mit zwei Argumenten: Wählt einen Rucksack aus, ermöglicht Rekursion und jede Farbe. Hier ist das zweite Argument nicht hue.
- Übergeben Sie für die oberste Ebene "backpack" anstelle von "my". für die Welt - "ground". Die Zahl an zweiter Stelle hingegen ist ein Farbfilter.

---

[ru](API-UO-FindType) · [en](API-UO-FindType-en) · [uk](API-UO-FindType-uk) · [de](API-UO-FindType-de) · [fr](API-UO-FindType-fr) · [it](API-UO-FindType-it) · [es](API-UO-FindType-es) · [zh-tw](API-UO-FindType-zh-tw) · [ja](API-UO-FindType-ja) · [ko](API-UO-FindType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

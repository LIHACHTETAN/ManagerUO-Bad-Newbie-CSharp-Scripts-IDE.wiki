# UO.InfoGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Öffnet einen detaillierten Textinspektor des Server-Gumps.

## Genaue Syntax

```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

## Parameter

- `gump` — Optionaler Fensterwähler. Integer oder numerische Zeichenfolge: Sucht zuerst nach einer genauen Übereinstimmung von GumpID/serial, dann nach dem Index mit 0. -1 ist der von diesem Skript ausgewählte Gump. Wenn er nicht vorhanden ist, ist er der letzte in der aktuellen Liste. Andere negative Integer behalten 32-Bit ID. Dies ist ein Selektor, im Gegensatz zum strengen GumpIndex in NumGump*.

## Rückgabewert

Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder Boolean interpretiert werden.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Der Inspektor zeigt serial/GumpID, Position, Abmessungen, Seiten, Schaltflächen und deren ButtonID, Schalter, Eingabefelder und Kontrollbaum. Text kann ausgewählt und kopiert werden.
- InfoGump ohne Argumente verwendet das ausgewählte/letzte Fenster. InfoGumps ohne Argumente zeigt die Indextabelle und ID aller Fenster. Das Argument für beide Befehle öffnet einen detaillierten Inspektor eines Fensters.
- Beim Öffnen des detaillierten Inspektors wird der untersuchte Gump für SendGumpSelect(buttonId) ausgewählt. Wenn kein Fenster vorhanden ist, wird eine Meldung angezeigt. Dies gibt kein Boolean zurück.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. InfoGump

Öffnet einen detaillierten Textinspektor des Server-Gumps.

Eingetragene Formulare:
```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

Getestetes Fragment C#:
```csharp
public void InfoGump()
        {
            // Action command: no active server gump is a normal no-op/error-report case,
            // not a runtime exception. The ClassicUO bridge reports the condition.
            bridge.ShowGumpInspector(-1);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `InfoGump`.

#### 2. InfoGump

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der Inspektor zeigt serial/GumpID, Position, Abmessungen, Seiten, Schaltflächen und deren ButtonID, Schalter, Eingabefelder und Kontrollbaum. Text kann ausgewählt und kopiert werden.

Getestetes Fragment C#:
```csharp
public void InfoGump(InjectionValue gump)
        {
            bridge.ShowGumpInspector(NumberConversions.ToInt(gump));
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `InfoGump`.

#### 3. ShowGumpInspector

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

InfoGump ohne Argumente verwendet das ausgewählte/letzte Fenster. InfoGumps ohne Argumente zeigt die Indextabelle und ID aller Fenster. Das Argument für beide Befehle öffnet einen detaillierten Inspektor eines Fensters.

Getestetes Fragment C#:
```csharp
public int ShowGumpInspector(int gumpId) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                Error($"UO.InfoGump: gump {gumpId} was not found");
                return 0;
            }

            _selectedServerGump = gump;
            List<Gump> gumps = ServerGumpsUnsafe();
            int index = gumps.IndexOf(gump);
            List<Control> controls = Descendants(gump).ToList();
            var document = new StringBuilder();
            document.AppendLine("_____ Basic InfoGump _____");
            document.AppendLine($"Index={index}");
            document.AppendLine($"Serial=0x{gump.LocalSerial:X8}");
            document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}");
            document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}");
            document.AppendLine($"ActivePage={gump.ActivePage}");
            document.AppendLine($"CanClose={gump.CanCloseWithRightClick}");
            document.AppendLine($"Controls={controls.Count}");
            document.AppendLine();
            document.AppendLine("Buttons:");
            foreach (Control button in controls.Where(IsButtonControl))
                document.AppendLine(DescribeControl(button));
            document.AppendLine();
            document.AppendLine("Checks / Radios:");
            foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" }))
                document.AppendLine(DescribeControl(checkbox));
            document.AppendLine();
            document.AppendLine("Text / Entries / HTML:");
            foreach (Control control in controls.Where(control => GetControlText(control) != null))
                document.AppendLine(DescribeControl(control));
            document.AppendLine();
            document.AppendLine("All controls:");
            for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++)
                document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}");

            // InfoGump is an explicit request to open the inspector. Do not gate it
            // behind the generic interactiveCommands flag used by target-style helpers.
            _infoGumpOpener(_world, $"Basic Gump Inspector [{index}]", document.ToString());
            return 1;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ShowGumpInspector`.

Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder Boolean interpretiert werden.


## Beispiele

### Öffnen Sie den Inspektor

```vb
# Öffnen Sie den Inspektor
#
# Öffnet einen detaillierten Textinspektor des Server-Gumps.
#
# Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder interpretiert werden
# Boolean.

SUB Main()
    # Keine Argumente: InfoGump zeigt das ausgewählte/letzte Fenster, InfoGumps zeigt die Liste der Fenster.

    UO.InfoGump()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Keine Argumente: InfoGump zeigt das ausgewählte/letzte Fenster, InfoGumps zeigt die Liste der Fenster.

### Forschungsspezifisch ID

```vb
# Forschungsspezifisch ID
#
# Öffnet einen detaillierten Textinspektor des Server-Gumps.
#
# Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder interpretiert werden
# Boolean.

SUB Main()
    # 0x87654321 ist ein Beispiel für ID mit dem höchstwertigen Bit. Es wird genau verglichen und nicht durch das letzte ersetzt
    # Fenster.

    UO.InfoGump(0x87654321)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x87654321 ist ein Beispiel für ID mit dem höchstwertigen Bit. Es wird genau verglichen und nicht durch das letzte Fenster ersetzt.

### Liste anzeigen, dann bestimmtes Fenster

```vb
# Liste anzeigen, dann bestimmtes Fenster
#
# Öffnet einen detaillierten Textinspektor des Server-Gumps.
#
# Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder interpretiert werden
# Boolean.

SUB Main()
    # Beim ersten Aufruf wird die Liste angezeigt. Dann wird GumpID des ersten Fensters gelesen und detailliert
    # Inspektor; Wenn ID gleich ist, wird die erste Übereinstimmung ausgewählt.

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beim ersten Aufruf wird die Liste angezeigt. Anschließend wird GumpID des ersten Fensters gelesen und der Detailinspektor geöffnet; Wenn ID gleich ist, wird die erste Übereinstimmung ausgewählt.

---

[ru](API-UO-InfoGump) · [en](API-UO-InfoGump-en) · [uk](API-UO-InfoGump-uk) · [de](API-UO-InfoGump-de) · [fr](API-UO-InfoGump-fr) · [it](API-UO-InfoGump-it) · [es](API-UO-InfoGump-es) · [zh-tw](API-UO-InfoGump-zh-tw) · [ja](API-UO-InfoGump-ja) · [ko](API-UO-InfoGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

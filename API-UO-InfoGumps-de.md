# UO.InfoGumps

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ohne Argument wird eine Liste der aktiven Server-Gumps geöffnet. mit einem Argument - ein detaillierter Inspektor des ausgewählten Gumps.

## Genaue Syntax

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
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

#### 1. InfoGumps

Ohne Argument wird eine Liste der aktiven Server-Gumps geöffnet. mit einem Argument - ein detaillierter Inspektor des ausgewählten Gumps.

Eingetragene Formulare:
```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

Getestetes Fragment C#:
```csharp
public void InfoGumps()
        {
            bridge.ShowGumpListInspector();
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `InfoGumps`.

#### 2. InfoGumps

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der Inspektor zeigt serial/GumpID, Position, Abmessungen, Seiten, Schaltflächen und deren ButtonID, Schalter, Eingabefelder und Kontrollbaum. Text kann ausgewählt und kopiert werden.

Getestetes Fragment C#:
```csharp
public void InfoGumps(InjectionValue gump)
        {
            InfoGump(gump);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `InfoGumps`.

#### 3. ShowGumpListInspector

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

InfoGump ohne Argumente verwendet das ausgewählte/letzte Fenster. InfoGumps ohne Argumente zeigt die Indextabelle und ID aller Fenster. Das Argument für beide Befehle öffnet einen detaillierten Inspektor eines Fensters.

Getestetes Fragment C#:
```csharp
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            var document = new StringBuilder();
            document.AppendLine("_____ Active Server Gumps _____");
            document.AppendLine($"Count={gumps.Count}");
            document.AppendLine();

            for (int index = 0; index < gumps.Count; index++)
            {
                Gump gump = gumps[index];
                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "
                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "
                    + $"Controls={Descendants(gump).Count()}");
            }

            // InfoGumps is likewise an explicit UI command and must open from
            // scripts/AutoLoad as well as chat/macro interactive runtimes.
            _infoGumpOpener(_world, "Basic Active Gumps", document.ToString());
            return gumps.Count;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ShowGumpListInspector`.

Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder Boolean interpretiert werden.


## Beispiele

### Öffnen Sie den Inspektor

```vb
# Öffnen Sie den Inspektor
#
# Ohne Argument wird eine Liste der aktiven Server-Gumps geöffnet. mit Argument - detaillierter Inspektor
# ausgewählter Gump.
#
# Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder interpretiert werden
# Boolean.

SUB Main()
    # Keine Argumente: InfoGump zeigt das ausgewählte/letzte Fenster, InfoGumps zeigt die Liste der Fenster.

    UO.InfoGumps()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Keine Argumente: InfoGump zeigt das ausgewählte/letzte Fenster, InfoGumps zeigt die Liste der Fenster.

### Forschungsspezifisch ID

```vb
# Forschungsspezifisch ID
#
# Ohne Argument wird eine Liste der aktiven Server-Gumps geöffnet. mit Argument - detaillierter Inspektor
# ausgewählter Gump.
#
# Unit – gibt nichts zurück. Das Ergebnis kann nicht als Bestätigung des Servers oder interpretiert werden
# Boolean.

SUB Main()
    # 0x87654321 ist ein Beispiel für ID mit dem höchstwertigen Bit. Es wird genau verglichen und nicht durch das letzte ersetzt
    # Fenster.

    UO.InfoGumps(0x87654321)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x87654321 ist ein Beispiel für ID mit dem höchstwertigen Bit. Es wird genau verglichen und nicht durch das letzte Fenster ersetzt.

### Liste anzeigen, dann bestimmtes Fenster

```vb
# Liste anzeigen, dann bestimmtes Fenster
#
# Ohne Argument wird eine Liste der aktiven Server-Gumps geöffnet. mit Argument - detaillierter Inspektor
# ausgewählter Gump.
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

[ru](API-UO-InfoGumps) · [en](API-UO-InfoGumps-en) · [uk](API-UO-InfoGumps-uk) · [de](API-UO-InfoGumps-de) · [fr](API-UO-InfoGumps-fr) · [it](API-UO-InfoGumps-it) · [es](API-UO-InfoGumps-es) · [zh-tw](API-UO-InfoGumps-zh-tw) · [ja](API-UO-InfoGumps-ja) · [ko](API-UO-InfoGumps-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.LastGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest ein Feld des ausgewählten Server-Gumps. Verwendet das von diesem Skript ausgewählte Fenster oder das letzte Element der aktuellen Liste.

## Genaue Syntax

```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

## Parameter

- `identifier` — Bei String wird die Groß-/Kleinschreibung nicht beachtet. Alle unterstützten Werte und Ergebnistypen werden im Abschnitt „Rückgaben“ aufgeführt. Unbekannter Name gibt eine leere Zeichenfolge zurück.
- `key` — Optional Integer, Standard -1. Index mit 0 für button/text/object/command; Dies ist keine ID-Steuerung. Ein negativer Index und das Überschreiten der Grenzen ergibt 0 für button oder eine leere Zeichenfolge für Textfelder. Der Rest des identifier verwendet nicht den key.

## Rückgabewert

Die Art des Ergebnisses hängt von identifier ab. Integer: buttonlen – Anzahl der regulären Tasten; button - ButtonID gemäß dem Index key; textlen – Anzahl der verfügbaren Textelemente; injid – aktueller Fensterindex; replyed - 0 (Antwortverlauf wird nicht gespeichert); inclient – 1 für ein gefundenes Live-Fenster, 0, falls nicht vorhanden; objectcount – Anzahl der Live-Steuerelemente, einschließlich verschachtelter. String: serial und gumpid - hex-Strings 0xXXXXXXXX; text – Elementtext am Index key; object – Name des Steuerungstyps; command – Beschreibung des Steuerelements (Typ, page, ID, Koordinaten, Abmessungen und unterstützte Felder). Wenn kein Fenster vorhanden ist, ergibt der numerische Wert identifier 0, string – einen leeren String. injid=0 ist ebenfalls ein gültiger erster Index: 0 allein beweist nicht das Fehlen eines Fensters. Dies ist nicht Array und nicht Pascal TGumpInfo.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- SelectGump/InfoGump gibt das ausgewählte Fenster nur im aktuellen runtime an. Wenn das ausgewählte Fenster geschlossen ist, wird das letzte Element in der aktuellen Liste verwendet, das nicht unbedingt das aktuellste Element ist.
- textlen/text beziehen sich auf die verfügbaren Textsteuerelemente, nicht auf den ursprünglichen String-Pool des Serverpakets. object/command beziehen sich auf den gesamten Baum der Live-Steuerelemente. Indizes aus verschiedenen Listen können nicht gemischt werden.
- Jeder Aufruf liest den aktuellen Zustand separat aus. Für übereinstimmende serial, GumpID und Listen verwenden Sie GetGumpInfo.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. LastGump

Liest ein Feld des ausgewählten Server-Gumps. Verwendet das von diesem Skript ausgewählte Fenster oder das letzte Element der aktuellen Liste.

Eingetragene Formulare:
```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.

Getestetes Fragment C#:
```csharp
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `LastGump`.

#### 2. LastGump

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

SelectGump/InfoGump setzt das ausgewählte Fenster nur im aktuellen runtime. Wenn das ausgewählte Fenster geschlossen ist, wird das letzte Element in der aktuellen Liste verwendet, das nicht unbedingt das aktuellste Element ist.

Getestetes Fragment C#:
```csharp
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `LastGump`.

#### 3. GetGumpValue

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

textlen/text beziehen sich auf die verfügbaren Textsteuerelemente, nicht auf den ursprünglichen String-Pool des Serverpakets. object/command beziehen sich auf den gesamten Baum der Live-Steuerelemente. Indizes aus verschiedenen Listen können nicht gemischt werden.

Getestetes Fragment C#:
```csharp
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                return string.Empty;
            }

            List<Control> controls = Descendants(gump).ToList();
            List<Control> buttons = controls.Where(IsButtonControl).ToList();
            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();
            switch ((identifier ?? string.Empty).ToLowerInvariant())
            {
                case "serial": return $"0x{gump.LocalSerial:X8}";
                case "gumpid": return $"0x{gump.ServerSerial:X8}";
                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);
                case "replyed": return "0";
                case "inclient": return gump.IsDisposed ? "0" : "1";
                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);
                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";
                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);
                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;
                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);
                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;
                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;
                default: return string.Empty;
            }
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGumpValue`.

Die Art des Ergebnisses hängt von identifier ab. Integer: buttonlen – Anzahl der regulären Tasten; button - ButtonID gemäß dem Index key; textlen – Anzahl der verfügbaren Textelemente; injid – aktueller Fensterindex; replyed - 0 (Antwortverlauf wird nicht gespeichert); inclient – 1 für ein gefundenes Live-Fenster, 0, falls nicht vorhanden; objectcount – Anzahl der Live-Steuerelemente, einschließlich verschachtelter. String: serial und gumpid - hex-Strings 0xXXXXXXXX; text – Elementtext am Index key; object – Name des Steuerungstyps; command – Beschreibung des Steuerelements (Typ, page, ID, Koordinaten, Abmessungen und unterstützte Felder). Wenn kein Fenster vorhanden ist, ergibt der numerische Wert identifier 0, string – einen leeren String. injid=0 ist ebenfalls ein gültiger erster Index: 0 allein beweist nicht das Fehlen eines Fensters. Dies ist nicht Array und nicht Pascal TGumpInfo.


## Beispiele

### Lesen Sie ID des ausgewählten Fensters

```vb
# Lesen Sie ID des ausgewählten Fensters
#
# Liest ein Feld des ausgewählten Server-Gumps. Verwendet das von diesem Skript ausgewählte Fenster oder
# das letzte Element der aktuellen Liste.
#
# Die Art des Ergebnisses hängt von identifier ab. Integer: buttonlen – Anzahl der regulären Tasten; button —
# ButtonID nach Index key; textlen – Anzahl der verfügbaren Textelemente; injid – aktueller Index
# Fenster; replyed - 0 (Antwortverlauf wird nicht gespeichert); inclient – 1 für gefundenes Live-Fenster, 0
# in Abwesenheit; objectcount – Anzahl der Live-Steuerelemente, einschließlich verschachtelter. String: serial und
# gumpid - hex-strings 0xXXXXXXXX; text – Elementtext am Index key; object – Typname
# Kontrolle; command – Beschreibung des Steuerelements (Typ, page, ID, Koordinaten, Abmessungen und unterstützt).
# Felder). Wenn kein Fenster vorhanden ist, ergibt der numerische Wert identifier 0, string – einen leeren String. injid=0
# ist auch ein gültiger erster Index: 0 allein beweist nicht das Fehlen eines Fensters. Das ist nicht der Fall
# Array und nicht Pascal TGumpInfo.

SUB Main()
    # gumpid und serial geben Zeilen zurück, die bereits in hex formatiert sind. Zusätzliches Hex ist nicht erforderlich. Leer
    # Linien bedeuten, dass beim Lesen kein Fenster vorhanden ist.

    VAR id = UO.LastGump('gumpid')
    VAR serial = UO.LastGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- gumpid und serial geben Zeilen zurück, die bereits in hex formatiert sind. Zusätzliches Hex ist nicht erforderlich. Leere Zeilen bedeuten, dass beim Lesen kein Fenster vorhanden ist.

### Liste ButtonID

```vb
# Liste ButtonID
#
# Liest ein Feld des ausgewählten Server-Gumps. Verwendet das von diesem Skript ausgewählte Fenster oder
# das letzte Element der aktuellen Liste.
#
# Die Art des Ergebnisses hängt von identifier ab. Integer: buttonlen – Anzahl der regulären Tasten; button —
# ButtonID nach Index key; textlen – Anzahl der verfügbaren Textelemente; injid – aktueller Index
# Fenster; replyed - 0 (Antwortverlauf wird nicht gespeichert); inclient – 1 für gefundenes Live-Fenster, 0
# in Abwesenheit; objectcount – Anzahl der Live-Steuerelemente, einschließlich verschachtelter. String: serial und
# gumpid - hex-strings 0xXXXXXXXX; text – Elementtext am Index key; object – Typname
# Kontrolle; command – Beschreibung des Steuerelements (Typ, page, ID, Koordinaten, Abmessungen und unterstützt).
# Felder). Wenn kein Fenster vorhanden ist, ergibt der numerische Wert identifier 0, string – einen leeren String. injid=0
# ist auch ein gültiger erster Index: 0 allein beweist nicht das Fehlen eines Fensters. Das ist nicht der Fall
# Array und nicht Pascal TGumpInfo.

SUB Main()
    # buttonlen – Anzahl der Tasten; i ist der Index der Zeile von 0 bis count-1. button - ID für die Antwort, nicht
    # Grafiken und kein Index. Wenn Sie das Fenster wechseln, lesen Sie die Liste erneut.

    VAR count = UO.LastGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.LastGump('button',i)
        UO.Print(STR(button))
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- buttonlen – Anzahl der Tasten; i ist der Index der Zeile von 0 bis count-1. button - ID für die Antwort, nicht für Grafiken oder Index. Wenn Sie das Fenster wechseln, lesen Sie die Liste erneut.

### Lesen Sie den Text nach der Auswahl

```vb
# Lesen Sie den Text nach der Auswahl
#
# Liest ein Feld des ausgewählten Server-Gumps. Verwendet das von diesem Skript ausgewählte Fenster oder
# das letzte Element der aktuellen Liste.
#
# Die Art des Ergebnisses hängt von identifier ab. Integer: buttonlen – Anzahl der regulären Tasten; button —
# ButtonID nach Index key; textlen – Anzahl der verfügbaren Textelemente; injid – aktueller Index
# Fenster; replyed - 0 (Antwortverlauf wird nicht gespeichert); inclient – 1 für gefundenes Live-Fenster, 0
# in Abwesenheit; objectcount – Anzahl der Live-Steuerelemente, einschließlich verschachtelter. String: serial und
# gumpid - hex-strings 0xXXXXXXXX; text – Elementtext am Index key; object – Typname
# Kontrolle; command – Beschreibung des Steuerelements (Typ, page, ID, Koordinaten, Abmessungen und unterstützt).
# Felder). Wenn kein Fenster vorhanden ist, ergibt der numerische Wert identifier 0, string – einen leeren String. injid=0
# ist auch ein gültiger erster Index: 0 allein beweist nicht das Fehlen eines Fensters. Das ist nicht der Fall
# Array und nicht Pascal TGumpInfo.

SUB Main()
    # 0x12345678 – Beispiel GumpID/serial, ersetzen Sie ID durch die gewünschte Form. text mit key=0 liest zuerst
    # zugängliche Textsteuerung; Dies ist eine andere Liste als button.
    # SelectGump meldet das Fehlen des angegebenen Fensters, blockiert jedoch nicht das nachfolgende Lesen: wann
    # Überprüfen Sie ggf. den zurückgegebenen gumpid separat.

    UO.SelectGump(0x12345678)
    IF UO.LastGump('inclient') THEN
        VAR count = UO.LastGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.LastGump('text',0))
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x12345678 – Beispiel GumpID/serial, ersetzen Sie ID durch die gewünschte Form. text mit key=0 liest das erste verfügbare Textsteuerelement; Dies ist eine andere Liste als button.
- SelectGump meldet das Fehlen des angegebenen Fensters, blockiert jedoch nicht das nachfolgende Lesen: Überprüfen Sie ggf. das zurückgegebene gumpid separat.

---

[ru](API-UO-LastGump) · [en](API-UO-LastGump-en) · [uk](API-UO-LastGump-uk) · [de](API-UO-LastGump-de) · [fr](API-UO-LastGump-fr) · [it](API-UO-LastGump-it) · [es](API-UO-LastGump-es) · [zh-tw](API-UO-LastGump-zh-tw) · [ja](API-UO-LastGump-ja) · [ko](API-UO-LastGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

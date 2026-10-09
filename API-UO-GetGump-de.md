# UO.GetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest ein Feld des ausgewählten Server-Gumps. Ermöglicht Ihnen, die Fensterauswahl explizit festzulegen.

## Genaue Syntax

```text
UO.GetGump(gumpId:Integer, identifier:String) -> Any
UO.GetGump(gumpId:Integer, identifier:String, key:Integer) -> Any
UO.GetGump(identifier:String) -> Any
UO.GetGump(identifier:String, key:Integer) -> Any
```

## Parameter

- `gumpId` — Optionaler erster Integer in den Formen (gumpId,identifier) und (gumpId,identifier,key). Integer oder numerische Zeichenfolge: Sucht zuerst nach einer genauen Übereinstimmung von GumpID/serial, dann nach dem Index mit 0. -1 ist der von diesem Skript ausgewählte Gump. Wenn er nicht vorhanden ist, ist er der letzte in der aktuellen Liste. Andere negative Integer behalten 32-Bit ID. Dies ist ein Selektor, im Gegensatz zum strengen GumpIndex in NumGump*.
- `identifier` — Bei String wird die Groß-/Kleinschreibung nicht beachtet. Alle unterstützten Werte und Ergebnistypen werden im Abschnitt „Rückgaben“ aufgeführt. Unbekannter Name gibt eine leere Zeichenfolge zurück.
- `key` — Optional Integer, Standard -1. Index mit 0 für button/text/object/command; Dies ist keine ID-Steuerung. Ein negativer Index und das Überschreiten der Grenzen ergibt 0 für button oder eine leere Zeichenfolge für Textfelder. Der Rest des identifier verwendet nicht den key.

## Rückgabewert

Die Art des Ergebnisses hängt von identifier ab. Integer: buttonlen – Anzahl der regulären Tasten; button - ButtonID gemäß dem Index key; textlen – Anzahl der verfügbaren Textelemente; injid – aktueller Fensterindex; replyed - 0 (Antwortverlauf wird nicht gespeichert); inclient – 1 für ein gefundenes Live-Fenster, 0, falls nicht vorhanden; objectcount – Anzahl der Live-Steuerelemente, einschließlich verschachtelter. String: serial und gumpid - hex-Strings 0xXXXXXXXX; text – Elementtext am Index key; object – Name des Steuerungstyps; command – Beschreibung des Steuerelements (Typ, page, ID, Koordinaten, Abmessungen und unterstützte Felder). Wenn kein Fenster vorhanden ist, ergibt der numerische Wert identifier 0, string – einen leeren String. injid=0 ist ebenfalls ein gültiger erster Index: 0 allein beweist nicht das Fehlen eines Fensters. Dies ist nicht Array und nicht Pascal TGumpInfo.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste.
- SelectGump/InfoGump gibt das ausgewählte Fenster nur im aktuellen runtime an. Wenn das ausgewählte Fenster geschlossen ist, wird das letzte Element in der aktuellen Liste verwendet, das nicht unbedingt das aktuellste Element ist.
- textlen/text beziehen sich auf die verfügbaren Textsteuerelemente, nicht auf den ursprünglichen String-Pool des Serverpakets. object/command beziehen sich auf den gesamten Baum der Live-Steuerelemente. Indizes aus verschiedenen Listen können nicht gemischt werden.
- Jeder Aufruf liest den aktuellen Zustand separat aus. Für übereinstimmende serial, GumpID und Listen verwenden Sie GetGumpInfo.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetGump

Liest ein Feld des ausgewählten Server-Gumps. Ermöglicht Ihnen, die Fensterauswahl explizit festzulegen. Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Unterschiedliche Anrufe sehen möglicherweise unterschiedliche Zustände der Liste. SelectGump/InfoGump gibt das ausgewählte Fenster nur im aktuellen runtime an. Wenn das ausgewählte Fenster geschlossen ist, wird das letzte Element in der aktuellen Liste verwendet, das nicht unbedingt das aktuellste Element ist. textlen/text beziehen sich auf die verfügbaren Textsteuerelemente, nicht auf den ursprünglichen String-Pool des Serverpakets. object/command beziehen sich auf den gesamten Baum der Live-Steuerelemente. Indizes aus verschiedenen Listen können nicht gemischt werden. Jeder Aufruf liest den aktuellen Zustand separat aus. Für übereinstimmende serial, GumpID und Listen verwenden Sie GetGumpInfo.

```csharp
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetGump`.

#### 2. GetGump

Die `GetGump`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetGump`.

#### 3. GetGump

Die `GetGump`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetGump`.

#### 4. GetGump

Die `GetGump`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetGumpValue` aufgerufen.

```csharp
public InjectionValue GetGump(int gumpId, string identifier, int key)
            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetGump`.

#### 5. GetGumpValue

Die `GetGumpValue`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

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

Ergebnis des externen Befehls: Die Art des Ergebnisses hängt von identifier ab. Integer: buttonlen – Anzahl der regulären Tasten; button - ButtonID gemäß dem Index key; textlen – Anzahl der verfügbaren Textelemente; injid – aktueller Fensterindex; replyed - 0 (Antwortverlauf wird nicht gespeichert); inclient – 1 für ein gefundenes Live-Fenster, 0, falls nicht vorhanden; objectcount – Anzahl der Live-Steuerelemente, einschließlich verschachtelter. String: serial und gumpid - hex-Strings 0xXXXXXXXX; text – Elementtext am Index key; object – Name des Steuerungstyps; command – Beschreibung des Steuerelements (Typ, page, ID, Koordinaten, Abmessungen und unterstützte Felder). Wenn kein Fenster vorhanden ist, ergibt der numerische Wert identifier 0, string – einen leeren String. injid=0 ist ebenfalls ein gültiger erster Index: 0 allein beweist nicht das Fehlen eines Fensters. Dies ist nicht Array und nicht Pascal TGumpInfo.


## Beispiele

### Lesen Sie ID des ausgewählten Fensters

```vb
# Lesen Sie ID des ausgewählten Fensters
#
# Liest ein Feld des ausgewählten Server-Gumps. Ermöglicht Ihnen, die Fensterauswahl explizit
# festzulegen.
#
# Die Art des Ergebnisses hängt von identifier ab. Integer: buttonlen – Anzahl der regulären
# Tasten; button - ButtonID gemäß dem Index key; textlen – Anzahl der verfügbaren Textelemente;
# injid – aktueller Fensterindex; replyed - 0 (Antwortverlauf wird nicht gespeichert); inclient
# – 1 für ein gefundenes Live-Fenster, 0, falls nicht vorhanden; objectcount – Anzahl der
# Live-Steuerelemente, einschließlich verschachtelter. String: serial und gumpid - hex-Strings
# 0xXXXXXXXX; text – Elementtext am Index key; object – Name des Steuerungstyps; command –
# Beschreibung des Steuerelements (Typ, page, ID, Koordinaten, Abmessungen und unterstützte
# Felder). Wenn kein Fenster vorhanden ist, ergibt der numerische Wert identifier 0, string –
# einen leeren String. injid=0 ist ebenfalls ein gültiger erster Index: 0 allein beweist nicht
# das Fehlen eines Fensters. Dies ist nicht Array und nicht Pascal TGumpInfo.

SUB Main()
    # gumpid und serial geben Zeilen zurück, die bereits in hex formatiert sind. Zusätzliches Hex
    # ist nicht erforderlich. Leere Zeilen bedeuten, dass beim Lesen kein Fenster vorhanden ist.

    # gumpid und serial geben Zeilen zurück, die bereits in hex formatiert sind. Zusätzliches Hex ist nicht erforderlich. Leere Zeilen bedeuten, dass beim Lesen kein Fenster vorhanden ist.
    VAR id = UO.GetGump('gumpid')
    VAR serial = UO.GetGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- gumpid und serial geben Zeilen zurück, die bereits in hex formatiert sind. Zusätzliches Hex ist nicht erforderlich. Leere Zeilen bedeuten, dass beim Lesen kein Fenster vorhanden ist.

### Liste ButtonID

```vb
# Liste ButtonID
#
# Liest ein Feld des ausgewählten Server-Gumps. Ermöglicht Ihnen, die Fensterauswahl explizit
# festzulegen.
#
# Die Art des Ergebnisses hängt von identifier ab. Integer: buttonlen – Anzahl der regulären
# Tasten; button - ButtonID gemäß dem Index key; textlen – Anzahl der verfügbaren Textelemente;
# injid – aktueller Fensterindex; replyed - 0 (Antwortverlauf wird nicht gespeichert); inclient
# – 1 für ein gefundenes Live-Fenster, 0, falls nicht vorhanden; objectcount – Anzahl der
# Live-Steuerelemente, einschließlich verschachtelter. String: serial und gumpid - hex-Strings
# 0xXXXXXXXX; text – Elementtext am Index key; object – Name des Steuerungstyps; command –
# Beschreibung des Steuerelements (Typ, page, ID, Koordinaten, Abmessungen und unterstützte
# Felder). Wenn kein Fenster vorhanden ist, ergibt der numerische Wert identifier 0, string –
# einen leeren String. injid=0 ist ebenfalls ein gültiger erster Index: 0 allein beweist nicht
# das Fehlen eines Fensters. Dies ist nicht Array und nicht Pascal TGumpInfo.

SUB Main()
    # buttonlen – Anzahl der Tasten; i ist der Index der Zeile von 0 bis count-1. button - ID für
    # die Antwort, nicht für Grafiken oder Index. Wenn Sie das Fenster wechseln, lesen Sie die Liste
    # erneut.

    # buttonlen – Anzahl der Tasten; i ist der Index der Zeile von 0 bis count-1. button - ID für die Antwort, nicht für Grafiken oder Index. Wenn Sie das Fenster wechseln, lesen Sie die Liste erneut.
    VAR count = UO.GetGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.GetGump('button',i)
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
# Liest ein Feld des ausgewählten Server-Gumps. Ermöglicht Ihnen, die Fensterauswahl explizit
# festzulegen.
#
# Die Art des Ergebnisses hängt von identifier ab. Integer: buttonlen – Anzahl der regulären
# Tasten; button - ButtonID gemäß dem Index key; textlen – Anzahl der verfügbaren Textelemente;
# injid – aktueller Fensterindex; replyed - 0 (Antwortverlauf wird nicht gespeichert); inclient
# – 1 für ein gefundenes Live-Fenster, 0, falls nicht vorhanden; objectcount – Anzahl der
# Live-Steuerelemente, einschließlich verschachtelter. String: serial und gumpid - hex-Strings
# 0xXXXXXXXX; text – Elementtext am Index key; object – Name des Steuerungstyps; command –
# Beschreibung des Steuerelements (Typ, page, ID, Koordinaten, Abmessungen und unterstützte
# Felder). Wenn kein Fenster vorhanden ist, ergibt der numerische Wert identifier 0, string –
# einen leeren String. injid=0 ist ebenfalls ein gültiger erster Index: 0 allein beweist nicht
# das Fehlen eines Fensters. Dies ist nicht Array und nicht Pascal TGumpInfo.

SUB Main()
    # 0x12345678 – Beispiel GumpID/serial, ersetzen Sie ID durch die gewünschte Form. text mit key=0
    # liest das erste verfügbare Textsteuerelement; Dies ist eine andere Liste als button.
    # SelectGump meldet das Fehlen des angegebenen Fensters, blockiert jedoch nicht das nachfolgende
    # Lesen: Überprüfen Sie ggf. das zurückgegebene gumpid separat.

    # 0x12345678 – Beispiel GumpID/serial, ersetzen Sie ID durch die gewünschte Form. text mit key=0 liest das erste verfügbare Textsteuerelement; Dies ist eine andere Liste als button.
    UO.SelectGump(0x12345678)
    IF UO.GetGump('inclient') THEN
        VAR count = UO.GetGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.GetGump('text',0))
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0x12345678 – Beispiel GumpID/serial, ersetzen Sie ID durch die gewünschte Form. text mit key=0 liest das erste verfügbare Textsteuerelement; Dies ist eine andere Liste als button.
- SelectGump meldet das Fehlen des angegebenen Fensters, blockiert jedoch nicht das nachfolgende Lesen: Überprüfen Sie ggf. das zurückgegebene gumpid separat.

---

[ru](API-UO-GetGump) · [en](API-UO-GetGump-en) · [uk](API-UO-GetGump-uk) · [de](API-UO-GetGump-de) · [fr](API-UO-GetGump-fr) · [it](API-UO-GetGump-it) · [es](API-UO-GetGump-es) · [zh-tw](API-UO-GetGump-zh-tw) · [ja](API-UO-GetGump-ja) · [ko](API-UO-GetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

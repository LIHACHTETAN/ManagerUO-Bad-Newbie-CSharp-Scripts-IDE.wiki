# UO.GetCliloc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.

## Genaue Syntax

```text
UO.GetCliloc(ObjID:Any) -> Any
```

## Parameter

- `ObjID` — Obligatorisches serial/ID-Objekt, nicht type und nicht cliloc. Zulässig sind Integer, Dezimal/hex-String, self, backpack, lasttarget, finditem oder der Name AddObject. 0 bedeutet kein Objekt.

## Rückgabewert

String – der Name und der Text der Eigenschaften, getrennt durch eine neue Zeile, oder nur der nicht leere Teil. Leere Zeichenfolge, wenn ObjID=0 oder wenn Eigenschaften nicht empfangen werden. Dies ist ein vorgefertigter Text; Numerisch ID cliloc und Parameter werden von GetTooltipRec zurückgegeben.

## Verhalten

- Wenn der Eintrag bereits in OPL vorhanden ist, wird sein Text sofort zurückgegeben. Wenn kein Eintrag vorhanden ist, wird eine Eigenschaftsanforderung gesendet und eine Antwort bis zu 200 ms mit einer Überprüfung alle 10 ms erwartet. Eine Pause garantiert keine Antwort.
- Wir benötigen ein zugängliches Objekt und Unterstützung für Eigenschaften durch den Server. Ein leeres Ergebnis ist kein Beweis für die Abwesenheit des Objekts: Verwenden Sie nur Exists.
- Der Text kann Server-Markup enthalten. Analysieren Sie numerische Eigenschaften nicht nach Zeilenposition. Verwenden Sie hierfür GetTooltipRec.
- Primärverzeichnis: 

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme. Zu diesem Zeitpunkt werden `GetTooltip` aufgerufen. Wenn der Eintrag bereits in OPL vorhanden ist, wird sein Text sofort zurückgegeben. Wenn kein Eintrag vorhanden ist, wird eine Eigenschaftsanforderung gesendet und eine Antwort bis zu 200 ms mit einer Überprüfung alle 10 ms erwartet. Eine Pause garantiert keine Antwort. Wir benötigen ein zugängliches Objekt und Unterstützung für Eigenschaften durch den Server. Ein leeres Ergebnis ist kein Beweis für die Abwesenheit des Objekts: Verwenden Sie nur Exists. Der Text kann Server-Markup enthalten. Analysieren Sie numerische Eigenschaften nicht nach Zeilenposition. Verwenden Sie hierfür GetTooltipRec. Primärverzeichnis: 

```csharp
case "getcliloc":
                case "gettooltip":
                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetTooltip

Die `GetTooltip`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetTooltip(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return string.Empty;

            string ReadTooltip() => Invoke(() =>
            {
                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))
                    return null;
                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;
                if (string.IsNullOrWhiteSpace(data)) return name;
                return name + Environment.NewLine + data;
            });

            string tooltip = ReadTooltip();
            if (tooltip != null)
                return tooltip;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 200;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                tooltip = ReadTooltip();
                if (tooltip != null)
                    return tooltip;
            }

            return string.Empty;
        }
        public int[] GetTooltipClilocs(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<int>();

            int[] ReadClilocs() => Invoke(() => _world.OPL.GetClilocs(serial));
            int[] clilocs = ReadClilocs();
            if (clilocs.Length != 0)
                return clilocs;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 120;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                clilocs = ReadClilocs();
                if (clilocs.Length != 0)
                    return clilocs;
            }

            return Array.Empty<int>();
        }
        public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<(int, string[])>();

            (int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
            var records = ReadRecords();
            if (records.Length != 0)
                return records;

            if (Invoke(() => _world.OPL.Contains(serial)))
                return records;
            for (int waited = 0; waited < 120; waited += 10)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                _cancellationToken.WaitHandle.WaitOne(10);
                records = ReadRecords();
                if (records.Length != 0)
                    return records;
            }

            _cancellationToken.ThrowIfCancellationRequested();
            return Array.Empty<(int, string[])>();
        }

        public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTooltip`.

Ergebnis des externen Befehls: String – der Name und der Text der Eigenschaften, getrennt durch einen Zeilenvorschub, oder nur der nicht leere Teil. Leere Zeichenfolge, wenn ObjID=0 oder wenn Eigenschaften nicht empfangen werden. Dies ist ein vorgefertigter Text; Numerisch ID cliloc und Parameter werden von GetTooltipRec zurückgegeben.


## Beispiele

### Eigenschaften des Artikels im Rucksack

```vb
# Eigenschaften des Artikels im Rucksack
#
# Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.
#
# String – der Name und der Text der Eigenschaften, getrennt durch eine neue Zeile, oder nur der
# nicht leere Teil. Leere Zeichenfolge, wenn ObjID=0 oder wenn Eigenschaften nicht empfangen
# werden. Dies ist ein vorgefertigter Text; Numerisch ID cliloc und Parameter werden von
# GetTooltipRec zurückgegeben.

SUB Main()
    # FindType: Gold 0x0EED, beliebig hue=-1, direkter Inhalt von backpack. ObjID=item - serial
    # gefunden.
    # Das Ergebnis von getter ist der Text, nicht die Goldmenge. Für die Menge verwenden Sie
    # FindCount(item).

    # FindType: Gold 0x0EED, beliebig hue=-1, direkter Inhalt von backpack. ObjID=item - serial gefunden.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        UO.Print(UO.GetCliloc(item))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FindType: Gold 0x0EED, beliebig hue=-1, direkter Inhalt von backpack. ObjID=item - serial gefunden.
- Das Ergebnis von getter ist der Text, nicht die Goldmenge. Für die Menge verwenden Sie FindCount(item).

### Behandeln Sie keine Antwort

```vb
# Behandeln Sie keine Antwort
#
# Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.
#
# String – der Name und der Text der Eigenschaften, getrennt durch eine neue Zeile, oder nur der
# nicht leere Teil. Leere Zeichenfolge, wenn ObjID=0 oder wenn Eigenschaften nicht empfangen
# werden. Dies ist ein vorgefertigter Text; Numerisch ID cliloc und Parameter werden von
# GetTooltipRec zurückgegeben.

SUB Main()
    # ObjID=lasttarget sollte auf das gewünschte Objekt zeigen.
    # Eine leere Zeichenfolge wird separat verarbeitet. Es ist nicht erforderlich, die Anfrage
    # automatisch in einer Endlosschleife zu wiederholen.

    # ObjID=lasttarget sollte auf das gewünschte Objekt zeigen.
    VAR text = UO.GetCliloc('lasttarget')
    IF text = '' THEN
        UO.Print('No properties received')
    ELSE
        UO.Print(text)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjID=lasttarget sollte auf das gewünschte Objekt zeigen.
- Eine leere Zeichenfolge wird separat verarbeitet. Es ist nicht erforderlich, die Anfrage automatisch in einer Endlosschleife zu wiederholen.

### Text bis zur nächsten Aktion speichern

```vb
# Text bis zur nächsten Aktion speichern
#
# Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.
#
# String – der Name und der Text der Eigenschaften, getrennt durch eine neue Zeile, oder nur der
# nicht leere Teil. Leere Zeichenfolge, wenn ObjID=0 oder wenn Eigenschaften nicht empfangen
# werden. Dies ist ein vorgefertigter Text; Numerisch ID cliloc und Parameter werden von
# GetTooltipRec zurückgegeben.

SUB Main()
    # id und saved sind separate Variablen: ein eindeutiger ID eines Objekts und eine Momentaufnahme
    # seines Textes.
    # saved ändert sich nicht automatisch, wenn sich die Eigenschaften auf dem Server später ändern.

    # id und saved sind separate Variablen: ein eindeutiger ID eines Objekts und eine Momentaufnahme seines Textes.
    VAR id = UO.GetSerial('lasttarget')
    VAR saved = UO.GetCliloc(id)
    UO.Print('Object: 0x' + Hex(id))
    UO.Print(saved)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- id und saved sind separate Variablen: ein eindeutiger ID eines Objekts und eine Momentaufnahme seines Textes.
- saved ändert sich nicht automatisch, wenn sich die Eigenschaften auf dem Server später ändern.

---

[ru](API-UO-GetCliloc) · [en](API-UO-GetCliloc-en) · [uk](API-UO-GetCliloc-uk) · [de](API-UO-GetCliloc-de) · [fr](API-UO-GetCliloc-fr) · [it](API-UO-GetCliloc-it) · [es](API-UO-GetCliloc-es) · [zh-tw](API-UO-GetCliloc-zh-tw) · [ja](API-UO-GetCliloc-ja) · [ko](API-UO-GetCliloc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

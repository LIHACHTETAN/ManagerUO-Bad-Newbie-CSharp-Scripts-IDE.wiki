# UO.GetEquipment

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Liste der Geräte auf Objektebenen ungleich Null.

## Genaue Syntax

```text
UO.GetEquipment(ID:Any) -> Any
```

## Parameter

- `ID` — Serial/ID eines bestimmten Objekts: Integer, dezimal/hex Zeichenfolge oder etablierter Alias self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type. Die Linien my/backpack wählen den Rucksack aus. Nur explizites 0-, "0"- oder "ground"-Auswahlland. Ein unbekannter Alias, ein fehlender Rucksack, ein negativer ID oder ein ungeeigneter Werttyp führen zu einem leeren Array.

## Rückgabewert

Array<Integer> – serial jedes Elements, dessen Container gleich ID und Layer ungleich Invalid ist. Für ground/0 wird ein leeres Array zurückgegeben. Ohne Einträge wird ein leeres Array zurückgegeben. Die Liste enthält ID, nicht type und keine Layer.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen.
- Es gibt kein rekursives Durchlaufen verschachtelter Taschen, kein Sortieren nach Entfernung oder keinen Ignore- oder FindDistance/FindVertical-Filter. Der Snapshot des regulären FindType ändert sich nicht.
- GetEquipment(self) umfasst den Rucksack und andere bekannte Nicht-Null-Schichten; Das bloße Vorhandensein einer Schicht bedeutet nicht, dass eine Waffe oder Rüstung getragen wird. GetContent(self) kann Ausrüstung enthalten, da sein übergeordnetes Element ein Charakter ist.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest die Liste der Geräte auf Objektebenen ungleich Null. Zu diesem Zeitpunkt werden `GetEquipment` und `GetContent` aufgerufen. Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter. Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen. Es gibt kein rekursives Durchlaufen verschachtelter Taschen, keine Sortierung nach Entfernung oder einen Ignore- oder FindDistance/FindVertical-Filter. Das Foto des regulären FindType ändert sich nicht. GetEquipment(self) umfasst den Rucksack und andere bekannte Nicht-Null-Schichten; Das bloße Vorhandensein einer Schicht bedeutet nicht, dass eine Waffe oder Rüstung getragen wird. GetContent(self) kann Ausrüstung enthalten, da sein übergeordnetes Element ein Charakter ist.

```csharp
case "getequipment":
                {
                    InjectionValue selection = arguments[0];
                    bool ground = false, explicitZero;
                    int container;
                    if (selection.Kind == InjectionValueKind.String)
                    {
                        string text = Text(0).Trim();
                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);
                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;
                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)
                            ? bridge.Backpack : GetObject(text);
                    }
                    else
                    {
                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)
                            return new InjectionValue(Array.Empty<InjectionValue>());
                        container = Arg(0);
                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;
                    }
                    // Only an explicit ground/zero selector may query world items.
                    if (container < 0 || container == 0 && !ground && !explicitZero)
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);
                    int[] items = equipment
                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)
                        : bridge.GetContent(container);
                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());
                }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetObject

Die `GetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetObject`.

#### 3. GetObject

Die `GetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetObject`.

#### 4. GetObject

Die `GetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetObject`.

#### 5. GetObject

Die `GetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; Funktion `GetObject`.

#### 6. GetEquipment

Die `GetEquipment`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)
            .Select(item => (int)item.Serial).ToArray());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetEquipment`.

#### 7. GetContent

Die `GetContent`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))
            .Select(item => (int)item.Serial).ToArray());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetContent`.

Das Ergebnis des externen Befehls: Array<Integer> - serial jedes Elements, dessen Container gleich ID und Layer ungleich Invalid ist. Für ground/0 wird ein leeres Array zurückgegeben. Ohne Einträge wird ein leeres Array zurückgegeben. Die Liste enthält ID, nicht type und keine Layer.


## Beispiele

### Listengröße abrufen

```vb
# Listengröße abrufen
#
# Liest die Liste der Geräte auf Objektebenen ungleich Null.
#
# Array<Integer> – serial jedes Elements, dessen Container gleich ID und Layer ungleich Invalid
# ist. Für ground/0 wird ein leeres Array zurückgegeben. Ohne Einträge wird ein leeres Array
# zurückgegeben. Die Liste enthält ID, nicht type und keine Layer.

SUB Main()
    # ID="self" – aktueller Charakter, seine direkten Gegenstände mit Layer ungleich Null werden
    # ausgewählt.
    # Länge – Anzahl der Datensätze/ID. Dies ist nicht die Summe von Amount in Stapeln. Die leere
    # Liste ergibt 0.

    # ID="self" – aktueller Charakter, seine direkten Gegenstände mit Layer ungleich Null werden ausgewählt.
    VAR items = UO.GetEquipment('self')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ID="self" – aktueller Charakter, seine direkten Gegenstände mit Layer ungleich Null werden ausgewählt.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Summe von Amount in Stapeln. Die leere Liste ergibt 0.

### Alle gefundenen ID umgehen

```vb
# Alle gefundenen ID umgehen
#
# Liest die Liste der Geräte auf Objektebenen ungleich Null.
#
# Array<Integer> – serial jedes Elements, dessen Container gleich ID und Layer ungleich Invalid
# ist. Für ground/0 wird ein leeres Array zurückgegeben. Ohne Einträge wird ein leeres Array
# zurückgegeben. Die Liste enthält ID, nicht type und keine Layer.

SUB Main()
    # ID="self" – aktueller Charakter, seine direkten Gegenstände mit Layer ungleich Null werden
    # ausgewählt.
    # items[i] – numerischer Wert serial. Hex wird nur für die Ausgabe verwendet. Die Schleife
    # greift nicht auf den letzten Index zu.

    # ID="self" – aktueller Charakter, seine direkten Gegenstände mit Layer ungleich Null werden ausgewählt.
    VAR items = UO.GetEquipment('self')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ID="self" – aktueller Charakter, seine direkten Gegenstände mit Layer ungleich Null werden ausgewählt.
- items[i] – numerischer Wert serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

### Überprüfen Sie den ersten Eintrag, bevor Sie ihn lesen

```vb
# Überprüfen Sie den ersten Eintrag, bevor Sie ihn lesen
#
# Liest die Liste der Geräte auf Objektebenen ungleich Null.
#
# Array<Integer> – serial jedes Elements, dessen Container gleich ID und Layer ungleich Invalid
# ist. Für ground/0 wird ein leeres Array zurückgegeben. Ohne Einträge wird ein leeres Array
# zurückgegeben. Die Liste enthält ID, nicht type und keine Layer.

SUB Main()
    # ID="self" – aktueller Charakter, seine direkten Gegenstände mit Layer ungleich Null werden
    # ausgewählt.
    # Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle
    # Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

    # ID="self" – aktueller Charakter, seine direkten Gegenstände mit Layer ungleich Null werden ausgewählt.
    VAR items = UO.GetEquipment('self')
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ID="self" – aktueller Charakter, seine direkten Gegenstände mit Layer ungleich Null werden ausgewählt.
- Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

---

[ru](API-UO-GetEquipment) · [en](API-UO-GetEquipment-en) · [uk](API-UO-GetEquipment-uk) · [de](API-UO-GetEquipment-de) · [fr](API-UO-GetEquipment-fr) · [it](API-UO-GetEquipment-it) · [es](API-UO-GetEquipment-es) · [zh-tw](API-UO-GetEquipment-zh-tw) · [ja](API-UO-GetEquipment-ja) · [ko](API-UO-GetEquipment-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

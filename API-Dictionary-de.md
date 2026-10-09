# Dictionary

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Dictionary() erzeugt eine Schlüssel/Wert-Sammlung. Methoden werden am Ergebnisobjekt aufgerufen. Zahlen und Text sind verschiedene Schlüssel; auch "ore" und "Ore" unterscheiden sich.

## Genaue Syntax

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```

## Parameter

- `source` — source: ohne Argument entsteht eine leere Sammlung. List akzeptiert Array oder List, Dictionary ein Dictionary. Der äußere Container wird kopiert, verschachtelte Referenzen bleiben gemeinsam.

## Rückgabewert

Der Erzeuger liefert Object:Dictionary. Item/Index/Get liefern einen Wert; Count zählt Schlüssel. ContainsKey/Remove liefern 1=TRUE oder 0=FALSE. Add/Set/Clear liefern Unit, Keys/Values neue Array-Werte. For Each liefert Einträge: Key() den Schlüssel, Value() seinen Wert.

## Verhalten

- index / key: List verwendet ganzzahlige numerische Positionen ab 0; Insert akzeptiert auch Count(). Dictionary-Schlüssel sind Text oder endliche Zahlen. Numerische 1 und 1.0 sind ein Schlüssel, Text "1" ein anderer.
- value: initialisierter Basic-Wert, auch Array oder Sammlung. Unit kann nicht gespeichert werden. Gleichheit vergleicht Zahlen, Text unter Beachtung der Großschreibung oder Referenzidentität.
- fallback: Get liefert den Ersatz bei fehlendem Schlüssel ohne Einfügung. Alle Argumente einschließlich fallback-Ausdruck werden vor dem Aufruf ausgewertet.
- Add lehnt vorhandene Schlüssel ohne Überschreiben ab. Set/Index erzeugt oder ersetzt. Item/Index benötigt einen vorhandenen Schlüssel, Get bietet einen Ersatz. Remove liefert 0 bei fehlendem Schlüssel, Clear leert alles.
- NaN, Unendlichkeit, Arrays, Objekte und Unit sind keine Schlüssel. Die Schlüsselreihenfolge ist nicht festgelegt. Jeder Eintrag behält sein eigenes Paar auch nach weiteren Iterationen.
- Keys/Values erzeugen flache Momentaufnahmen. Keys() beim Löschen/Ersetzen durchlaufen; direktes For Each über das Dictionary liefert Eintragsobjekte.
- Änderungen während direktem For Each, auch Set, lösen beim nächsten Schritt einen abfangbaren Fehler aus. Try/Finally wird abgewickelt. Abgelehnte Änderungen bewahren die Daten.
- Aliase und ByVal teilen die Sammlung. Kopien und Momentaufnahmen kopieren nur den äußeren Container. Indiziertes ByRef und zusammengesetzte Zuweisung werten Container/Schlüssel einmal aus; eine neue Variablenzuweisung lenkt die Rückschreibung nicht um.
- Dies sind lokale Skriptdaten. Die Methoden bewegen keine Spielgegenstände und verwenden kein Netzwerk. Ein als Element gespeicherter Stapel belegt eine Position.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Die Erstellung von Dictionary und nachfolgende explizite Aufrufe von Objektmethoden aus den Beispielen werden analysiert. Der Konstruktor erstellt ein leeres Wörterbuch oder kopiert Einträge; Add und indiziertes GetAt werden in separaten Vorgängen für das resultierende Objekt ausgeführt.

#### 1. BasicDictionary

Dictionary() erstellt ein Schlüssel→Wert-Wörterbuch. Methoden werden für das empfangene Objekt aufgerufen. Numerische und Texttasten sind unterschiedlich; "ore" und "Ore" sind unterschiedliche Schlüssel. index / key: Position List ist ein ganzzahliger numerischer Wert von 0; Insert ermöglicht auch Count(). Schlüssel Dictionary – Text oder Endnummer. Die Zahlen 1 und 1.0 sind ein Schlüssel, die Zeichenfolge "1" ein anderer. value: Initialisierter Wert von Basic, einschließlich Arrays und verschachtelten Sammlungen. Unit kann nicht gespeichert werden. Es werden numerische Werte, Groß-/Kleinschreibung beachtender Text oder die Identität von Array-/Objektreferenzen verglichen. fallback: Get gibt diesen Wert zurück, wenn kein Schlüssel vorhanden ist, ohne ihn hinzuzufügen. Alle Argumente, einschließlich des Ausdrucks fallback, werden vor dem Aufruf der Methode ausgewertet. Add überschreibt den vorhandenen Schlüssel nicht, sondern erzeugt einen Fehler. Set und der Schlüsseleintrag fügen einen Wert hinzu oder ersetzen ihn. Item/index erfordert einen Schlüssel, Get erlaubt einen Fallback-Wert. Remove gibt 0 zurück, wenn kein Schlüssel vorhanden ist; Clear löscht das Wörterbuch. NaN, Unendlichkeit, Arrays, Objekte und Unit sind als Schlüssel nicht zulässig. Die Reihenfolge der Schlüssel ist nicht garantiert. Jeder Sucheintrag speichert sein eigenes Paar; Der gespeicherte Datensatz wird in der nächsten Iteration nicht geändert. Keys/Values geben flache Kopien zurück. Zum Entfernen/Ersetzen beim Iterieren verwenden Sie Keys(); For Each erzeugt Datensatzobjekte mithilfe des Wörterbuchs selbst. Das Ändern der Sammlung während der sofortigen Ausführung von For Each, einschließlich Set, führt im nächsten Schritt zu einem abfangbaren Fehler. Try/Finally wird korrekt beendet. Bei einer fehlgeschlagenen Änderung bleiben die Originaldaten erhalten. ByVal-Aliase und Argumente nutzen eine gemeinsame Sammlung. Der Kopierkonstruktor und Snapshots kopieren nur den äußeren Container. Indizierter ByRef und zusammengesetzte Zuweisung werten den Container/Schlüssel einmal aus; Durch das Ersetzen einer Variablen wird der Schreibvorgang nicht umgeleitet. Hierbei handelt es sich um lokale Skriptdaten: Die Methoden übertragen keine Gegenstände im Spiel und greifen nicht auf das Netzwerk zu. Ein von einem Element gespeicherter Stapel belegt eine Listenposition.

```csharp
private static InjectionObject BasicDictionary() => new DictionaryObject();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicDictionary`.

#### 2. BasicDictionary

Die `BasicDictionary`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private static InjectionObject BasicDictionary(InjectionValue source) => new DictionaryObject(source);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicDictionary`.

#### 3. DictionaryObject

Die `DictionaryObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal DictionaryObject() : base("Dictionary")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue, InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Get", (Func<InjectionValue, InjectionValue, InjectionValue>)Get));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("ContainsKey", (Func<InjectionValue, int>)ContainsKey));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Keys", (Func<InjectionValue[]>)Keys));
            Register(new NativeSubrutineDefinition("Values", (Func<InjectionValue[]>)Values));
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; Funktion `DictionaryObject`.

#### 4. DictionaryObject

Die `DictionaryObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Fehlerzweige werfen StatementFailedException: Bedingungen sind im Code angegeben.

```csharp
internal DictionaryObject(InjectionValue source) : this()
        {
            if (!(source.Object is DictionaryObject dictionary))
                throw new StatementFailedException("Dictionary(source) requires a Dictionary.");
            lock (dictionary.gate)
                foreach (var entry in dictionary.items) items.Add(entry.Key, entry.Value);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; Funktion `DictionaryObject`.

#### 5. Add

Die `Add`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Fehlerzweige werfen StatementFailedException: Bedingungen sind im Code angegeben.

```csharp
public void Add(InjectionValue key, InjectionValue value)
        {
            CollectionArguments.Key(key);
            CollectionArguments.Value(value);
            lock (gate)
            {
                if (items.ContainsKey(key)) throw new StatementFailedException($"Dictionary already contains key '{key}'.");
                items.Add(key, value);
                version++;
            }
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; Funktion `Add`.

#### 6. GetAt

Die `GetAt`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Fehlerzweige werfen StatementFailedException: Bedingungen sind im Code angegeben.

```csharp
public InjectionValue GetAt(InjectionValue key)
        {
            CollectionArguments.Key(key);
            lock (gate)
            {
                if (items.TryGetValue(key, out var value)) return value;
                throw new StatementFailedException($"Dictionary key '{key}' was not found.");
            }
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; Funktion `GetAt`.

Ergebnis des externen Befehls: Der Konstruktor gibt Object:Dictionary zurück. Item, Leseindex und Get-Rückgabewert; Count – Anzahl der Schlüssel. ContainsKey/Remove gibt 1=TRUE oder 0=FALSE zurück. Add/Set/Clear Rückgabe Unit; Keys/Values – neuer Array. For Each erzeugt Datensätze: Key() gibt den Schlüssel zurück, Value() gibt den Wert zurück.


## Beispiele

### Schlüsseltypen und Ersatz

```vb
# Schlüsseltypen und Ersatz
#
# Dictionary() erzeugt eine Schlüssel/Wert-Sammlung. Methoden werden am Ergebnisobjekt
# aufgerufen. Zahlen und Text sind verschiedene Schlüssel; auch "ore" und "Ore" unterscheiden
# sich.
#
# Der Erzeuger liefert Object:Dictionary. Item/Index/Get liefern einen Wert; Count zählt
# Schlüssel. ContainsKey/Remove liefern 1=TRUE oder 0=FALSE. Add/Set/Clear liefern Unit,
# Keys/Values neue Array-Werte. For Each liefert Einträge: Key() den Schlüssel, Value() seinen
# Wert.

Option Explicit On
Sub Main()
    # "ore" wird von 5 auf 8 geändert. Zahlenschlüssel 1 speichert 2, Textschlüssel "1" speichert 3.
    # Get("wood",7) liefert 7 ohne Einfügung. Main liefert 8*100+2*10+3+7, Integer 830.

    Var values = Dictionary()
    values.Add("ore", 5)
    values.Set("ore", 8)
    values[1] = 2
    values["1"] = 3
    Return values.Item("ore")*100 + values[1]*10 + values["1"] + values.Get("wood", 7)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- "ore" wird von 5 auf 8 geändert. Zahlenschlüssel 1 speichert 2, Textschlüssel "1" speichert 3. Get("wood",7) liefert 7 ohne Einfügung. Main liefert 8*100+2*10+3+7, Integer 830.

### Einträge, Momentaufnahmen und Löschen

```vb
# Einträge, Momentaufnahmen und Löschen
#
# Dictionary() erzeugt eine Schlüssel/Wert-Sammlung. Methoden werden am Ergebnisobjekt
# aufgerufen. Zahlen und Text sind verschiedene Schlüssel; auch "ore" und "Ore" unterscheiden
# sich.
#
# Der Erzeuger liefert Object:Dictionary. Item/Index/Get liefern einen Wert; Count zählt
# Schlüssel. ContainsKey/Remove liefern 1=TRUE oder 0=FALSE. Add/Set/Clear liefern Unit,
# Keys/Values neue Array-Werte. For Each liefert Einträge: Key() den Schlüssel, Value() seinen
# Wert.

Option Explicit On
Sub Main()
    # Die Werte ergeben 5. Keys() erlaubt Löschen beim Durchlaufen. copied behält ore=2, snapshot
    # zwei Werte. Nach Clear gilt Count()=0. Main liefert 5*100+2*10+2+0, Integer 522.

    Var values = Dictionary()
    values.Add("ore", 2)
    values.Add("wood", 3)
    Var copied = Dictionary(values)
    Var snapshot = values.Values()
    Var total = 0
    For Each entry In values
        If values.ContainsKey(entry.Key()) Then
            total += entry.Value()
        End If
    Next
    For Each key In values.Keys()
        values.Remove(key)
    Next
    values.Clear()
    Return total*100 + copied["ore"]*10 + GetArrayLength(snapshot) + values.Count()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Werte ergeben 5. Keys() erlaubt Löschen beim Durchlaufen. copied behält ore=2, snapshot zwei Werte. Nach Clear gilt Count()=0. Main liefert 5*100+2*10+2+0, Integer 522.

### Doppelten Schlüssel abfangen

```vb
# Doppelten Schlüssel abfangen
#
# Dictionary() erzeugt eine Schlüssel/Wert-Sammlung. Methoden werden am Ergebnisobjekt
# aufgerufen. Zahlen und Text sind verschiedene Schlüssel; auch "ore" und "Ore" unterscheiden
# sich.
#
# Der Erzeuger liefert Object:Dictionary. Item/Index/Get liefern einen Wert; Count zählt
# Schlüssel. ContainsKey/Remove liefern 1=TRUE oder 0=FALSE. Add/Set/Clear liefern Unit,
# Keys/Values neue Array-Werte. For Each liefert Einträge: Key() den Schlüssel, Value() seinen
# Wert.

Option Explicit On
Sub Main()
    # Das erste Add speichert ore=4. Das zweite mit 7 erzeugt einen Fehler, Catch setzt caught=1.
    # ore=4 bleibt erhalten. Main liefert 4*10+1, Integer 41.

    Var values = Dictionary()
    values.Add("ore", 4)
    Var caught = 0
    Try
        values.Add("ore", 7)
    Catch problem
        caught = 1
    End Try
    Return values["ore"]*10 + caught
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Das erste Add speichert ore=4. Das zweite mit 7 erzeugt einen Fehler, Catch setzt caught=1. ore=4 bleibt erhalten. Main liefert 4*10+1, Integer 41.

---

[ru](API-Dictionary) · [en](API-Dictionary-en) · [uk](API-Dictionary-uk) · [de](API-Dictionary-de) · [fr](API-Dictionary-fr) · [it](API-Dictionary-it) · [es](API-Dictionary-es) · [zh-tw](API-Dictionary-zh-tw) · [ja](API-Dictionary-ja) · [ko](API-Dictionary-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

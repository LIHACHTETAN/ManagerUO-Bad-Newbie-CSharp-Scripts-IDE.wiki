# Dictionary

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Dictionary() creates a key/value collection. Use methods on the returned object. Numeric and textual keys are distinct; "ore" and "Ore" are different keys.

## Exact syntax

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```

## Parameters

- `source` — source: omitted means empty; List accepts an array or List, Dictionary accepts a Dictionary. Copying creates independent containers with shared nested object/array references.

## Returns

The factory returns an Object:Dictionary. Item/index/Get return a value; Count returns key count. ContainsKey/Remove return 1=TRUE or 0=FALSE. Add/Set/Clear return Unit. Keys/Values return new Arrays. For Each yields entries: Key() returns the key; Value() returns its stored value.

## Behavior

- index / key: List positions are numeric whole numbers, starting at 0; Insert also accepts Count(). Dictionary accepts text or finite numbers. Numeric 1 and 1.0 denote one key; text "1" is different.
- value: an initialized Basic value, including nested arrays/collections. Unit cannot be stored. Equality compares numeric values, case-sensitive text, or array/object identity.
- fallback: Get returns this value for an absent key without inserting it. Arguments, including fallback expressions, evaluate before the method call.
- Add rejects an existing key without overwriting it. Set/index assignment creates or replaces a key. Item/index requires an existing key; Get provides a fallback. Remove returns 0 when absent; Clear empties the dictionary.
- NaN, infinity, arrays, objects and Unit are invalid keys. Key order is unspecified. Each iterator entry preserves its own key/value pair; retaining an entry does not make it follow later entries.
- Keys/Values return shallow snapshots. Iterate Keys() to remove or replace dictionary entries; For Each over the dictionary itself yields entry objects.
- Changing a collection during its direct For Each enumeration, including Set, raises a catchable error on the next step. Try/Finally still unwinds. Failed mutations leave values unchanged.
- Aliases and ByVal arguments share the collection. Copy constructors and snapshots duplicate the outer container only. Indexed ByRef and compound assignment evaluate the receiver/key once; replacing the variable cannot redirect the captured write.
- These collections hold local script data; their methods do not move game items or access the network. A stack stored as one element still occupies one list position.

### Internal functions: parameters, state and actual implementation

The creation of Dictionary and subsequent explicit calls to object methods from the examples are analyzed. The constructor creates an empty dictionary or copies entries; Add and indexed GetAt are performed in separate operations on the resulting object.

#### 1. BasicDictionary

Dictionary() creates a key → value dictionary. Methods are called on the received object. Numeric and text keys are different; "ore" and "Ore" are different keys. index / key: position List is an integer numeric value from 0; Insert also allows Count(). Key Dictionary - text or final number. Numeric 1 and 1.0 are one key, string "1" is another. value: Initialized value of Basic, including arrays and nested collections. Unit cannot be stored. Numeric values, case-sensitive text, or identity of array/object references are compared. fallback: Get returns this value if there is no key, without adding it. All arguments, including the expression fallback, are evaluated before the method is called. Add does not overwrite the existing key, but produces an error. Set and the key entry add or replace a value. Item/index requires a key, Get allows a fallback value. Remove returns 0 if there is no key; Clear clears the dictionary. NaN, infinity, arrays, objects, and Unit are not allowed as keys. The order of the keys is not guaranteed. Each search entry stores its own pair; the saved record is not changed in the next iteration. Keys/Values return shallow copies. To remove/replace when iterating, use Keys(); For Each produces record objects using the dictionary itself. Changing the collection during immediate For Each, including Set, causes a catchable error in the next step. Try/Finally exits correctly. A failed change retains the original data. ByVal aliases and arguments share a common collection. The copy constructor and snapshots only copy the outer container. Indexed ByRef and compound assignment evaluate the container/key once; replacing a variable does not redirect the write. This is local script data: the methods do not transfer items in the game and do not access the network. A stack stored by one element occupies one list position.

```csharp
private static InjectionObject BasicDictionary() => new DictionaryObject();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicDictionary`.

#### 2. BasicDictionary

The `BasicDictionary` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private static InjectionObject BasicDictionary(InjectionValue source) => new DictionaryObject(source);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicDictionary`.

#### 3. DictionaryObject

The `DictionaryObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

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

Project source: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; function `DictionaryObject`.

#### 4. DictionaryObject

The `DictionaryObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. Error branches throw StatementFailedException: conditions are given in the code.

```csharp
internal DictionaryObject(InjectionValue source) : this()
        {
            if (!(source.Object is DictionaryObject dictionary))
                throw new StatementFailedException("Dictionary(source) requires a Dictionary.");
            lock (dictionary.gate)
                foreach (var entry in dictionary.items) items.Add(entry.Key, entry.Value);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; function `DictionaryObject`.

#### 5. Add

The `Add` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. Error branches throw StatementFailedException: conditions are given in the code.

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

Project source: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; function `Add`.

#### 6. GetAt

The `GetAt` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. Error branches throw StatementFailedException: conditions are given in the code.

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

Project source: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; function `GetAt`.

Result of the external command: The constructor returns Object:Dictionary. Item, read index and Get return value; Count — number of keys. ContainsKey/Remove returns 1=TRUE or 0=FALSE. Add/Set/Clear return Unit; Keys/Values - new Array. For Each produces records: Key() returns the key, Value() returns the value.


## Examples

### Key types and fallback

```vb
# Key types and fallback
#
# Dictionary() creates a key/value collection. Use methods on the returned object. Numeric and
# textual keys are distinct; "ore" and "Ore" are different keys.
#
# The factory returns an Object:Dictionary. Item/index/Get return a value; Count returns key
# count. ContainsKey/Remove return 1=TRUE or 0=FALSE. Add/Set/Clear return Unit. Keys/Values
# return new Arrays. For Each yields entries: Key() returns the key; Value() returns its stored
# value.

Option Explicit On
Sub Main()
    # "ore" changes from 5 to 8. Numeric key 1 stores 2; text key "1" stores 3. Get("wood",7)
    # returns fallback 7 without adding a key. Main returns 8*100+2*10+3+7, Integer 830.

    Var values = Dictionary()
    values.Add("ore", 5)
    values.Set("ore", 8)
    values[1] = 2
    values["1"] = 3
    Return values.Item("ore")*100 + values[1]*10 + values["1"] + values.Get("wood", 7)
End Sub
```

**Parameter and execution notes:**

- "ore" changes from 5 to 8. Numeric key 1 stores 2; text key "1" stores 3. Get("wood",7) returns fallback 7 without adding a key. Main returns 8*100+2*10+3+7, Integer 830.

### Entries, snapshots and deletion

```vb
# Entries, snapshots and deletion
#
# Dictionary() creates a key/value collection. Use methods on the returned object. Numeric and
# textual keys are distinct; "ore" and "Ore" are different keys.
#
# The factory returns an Object:Dictionary. Item/index/Get return a value; Count returns key
# count. ContainsKey/Remove return 1=TRUE or 0=FALSE. Add/Set/Clear return Unit. Keys/Values
# return new Arrays. For Each yields entries: Key() returns the key; Value() returns its stored
# value.

Option Explicit On
Sub Main()
    # The two entry values sum to 5. Keys() snapshots permit removal while iterating. copied retains
    # ore=2 and snapshot retains two values. Clear leaves Count()=0. Main returns 5*100+2*10+2+0,
    # Integer 522.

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

**Parameter and execution notes:**

- The two entry values sum to 5. Keys() snapshots permit removal while iterating. copied retains ore=2 and snapshot retains two values. Clear leaves Count()=0. Main returns 5*100+2*10+2+0, Integer 522.

### Duplicate-key recovery

```vb
# Duplicate-key recovery
#
# Dictionary() creates a key/value collection. Use methods on the returned object. Numeric and
# textual keys are distinct; "ore" and "Ore" are different keys.
#
# The factory returns an Object:Dictionary. Item/index/Get return a value; Count returns key
# count. ContainsKey/Remove return 1=TRUE or 0=FALSE. Add/Set/Clear return Unit. Keys/Values
# return new Arrays. For Each yields entries: Key() returns the key; Value() returns its stored
# value.

Option Explicit On
Sub Main()
    # The first Add stores ore=4. The second Add with value 7 raises an error; Catch sets caught=1.
    # The original ore=4 is retained. Main returns 4*10+1, Integer 41.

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

**Parameter and execution notes:**

- The first Add stores ore=4. The second Add with value 7 raises an error; Catch sets caught=1. The original ore=4 is retained. Main returns 4*10+1, Integer 41.

---

[ru](API-Dictionary) · [en](API-Dictionary-en) · [uk](API-Dictionary-uk) · [de](API-Dictionary-de) · [fr](API-Dictionary-fr) · [it](API-Dictionary-it) · [es](API-Dictionary-es) · [zh-tw](API-Dictionary-zh-tw) · [ja](API-Dictionary-ja) · [ko](API-Dictionary-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

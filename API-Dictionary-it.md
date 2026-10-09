# Dictionary

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Dictionary() crea una raccolta chiave → valore. Usare i metodi dell’oggetto restituito. Chiavi numeriche e testuali sono distinte; anche "ore" e "Ore" differiscono.

## Sintassi esatta

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```

## Parametri

- `source` — source: omesso crea una raccolta vuota. List accetta array o List; Dictionary accetta Dictionary. Si copia il contenitore esterno, condividendo i riferimenti annidati.

## Restituisce

Il costruttore restituisce Object:Dictionary. Item/indice/Get restituiscono valori; Count conta le chiavi. ContainsKey/Remove restituiscono 1=TRUE o 0=FALSE. Add/Set/Clear restituiscono Unit; Keys/Values, nuovi Array. For Each produce voci: Key() restituisce la chiave e Value() il valore.

## Comportamento

- index / key: posizioni List numeriche intere da 0; Insert accetta anche Count(). Le chiavi Dictionary sono testo o numeri finiti. I numeri 1 e 1.0 identificano una chiave; il testo "1" un’altra.
- value: valore Basic inizializzato, anche array o raccolta. Unit non può essere memorizzato. Uguaglianza numerica, testo sensibile alle maiuscole o identità dei riferimenti.
- fallback: Get restituisce questo valore per una chiave assente, senza inserirla. Tutti gli argomenti, inclusa l’espressione fallback, si valutano prima della chiamata.
- Add rifiuta una chiave esistente senza sovrascrivere. Set/indice crea o sostituisce; Item/indice richiede la chiave, Get offre un valore di riserva. Remove restituisce 0 se assente, Clear svuota tutto.
- NaN, infinito, array, oggetti e Unit non sono chiavi valide. L’ordine non è garantito. Ogni voce conserva la propria coppia anche passando all’iterazione successiva.
- Keys/Values creano copie superficiali. Scorrere Keys() per eliminare/sostituire; For Each sul dizionario produce oggetti voce.
- Modificare durante For Each diretto, anche con Set, genera un errore intercettabile al passo successivo. Try/Finally si conclude correttamente. Le modifiche rifiutate conservano i dati.
- Alias e ByVal condividono la raccolta. Copie e istantanee duplicano solo il contenitore esterno. ByRef indicizzato e assegnazione composta valutano contenitore/chiave una volta; sostituire la variabile non reindirizza la scrittura.
- Sono dati locali dello script: i metodi non spostano oggetti di gioco né usano la rete. Una pila memorizzata come elemento occupa una posizione.

### Funzioni interne: parametri, stato e effettiva implementazione

Viene analizzata la creazione di Dictionary e le successive chiamate esplicite ai metodi oggetto dagli esempi. Il costruttore crea un dizionario vuoto o copia le voci; Add e GetAt indicizzato vengono eseguiti in operazioni separate sull'oggetto risultante.

#### 1. BasicDictionary

Dictionary() crea un dizionario chiave → valore. I metodi vengono chiamati sull'oggetto ricevuto. I tasti numerici e di testo sono diversi; "ore" e "Ore" sono chiavi diverse. index / key: la posizione List è un valore numerico intero da 0; Insert consente anche Count(). Tasto Dictionary - testo o numero finale. I numeri 1 e 1.0 sono un tasto, la stringa "1" è un'altra. value: valore inizializzato di Basic, inclusi array e raccolte annidate. Unit non può essere memorizzato. Vengono confrontati i valori numerici, il testo con distinzione tra maiuscole e minuscole o l'identità dei riferimenti a matrice/oggetto. fallback: Get restituisce questo valore se non è presente alcuna chiave, senza aggiungerla. Tutti gli argomenti, inclusa l'espressione fallback, vengono valutati prima che venga chiamato il metodo. Add non sovrascrive la chiave esistente, ma produce un errore. Set e l'immissione della chiave aggiungono o sostituiscono un valore. Item/index richiede una chiave, Get consente un valore di fallback. Remove restituisce 0 se non è presente alcuna chiave; Clear cancella il dizionario. NaN, infinito, matrici, oggetti e Unit non sono consentiti come chiavi. L'ordine delle chiavi non è garantito. Ciascuna voce di ricerca memorizza la propria coppia; il record salvato non viene modificato nell'iterazione successiva. Keys/Values restituiscono copie poco profonde. Per rimuovere/sostituire durante l'iterazione, utilizzare Keys(); For Each produce oggetti record utilizzando il dizionario stesso. La modifica della raccolta durante For Each immediato, incluso Set, provoca un errore rilevabile nel passaggio successivo. Try/Finally esce correttamente. Una modifica non riuscita conserva i dati originali. Gli alias e gli argomenti ByVal condividono una raccolta comune. Il costruttore di copia e gli snapshot copiano solo il contenitore esterno. ByRef indicizzato e assegnazione composta valutano il contenitore/chiave una volta; la sostituzione di una variabile non reindirizza la scrittura. Si tratta di dati di script locali: i metodi non trasferiscono elementi nel gioco e non accedono alla rete. Uno stack memorizzato da un elemento occupa una posizione nell'elenco.

```csharp
private static InjectionObject BasicDictionary() => new DictionaryObject();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicDictionary`.

#### 2. BasicDictionary

Il metodo `BasicDictionary` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private static InjectionObject BasicDictionary(InjectionValue source) => new DictionaryObject(source);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicDictionary`.

#### 3. DictionaryObject

Il metodo `DictionaryObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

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

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; funzione `DictionaryObject`.

#### 4. DictionaryObject

Il metodo `DictionaryObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. I rami di errore lanciano StatementFailedException: le condizioni sono fornite nel codice.

```csharp
internal DictionaryObject(InjectionValue source) : this()
        {
            if (!(source.Object is DictionaryObject dictionary))
                throw new StatementFailedException("Dictionary(source) requires a Dictionary.");
            lock (dictionary.gate)
                foreach (var entry in dictionary.items) items.Add(entry.Key, entry.Value);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; funzione `DictionaryObject`.

#### 5. Add

Il metodo `Add` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. I rami di errore lanciano StatementFailedException: le condizioni sono fornite nel codice.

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

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; funzione `Add`.

#### 6. GetAt

Il metodo `GetAt` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. I rami di errore lanciano StatementFailedException: le condizioni sono fornite nel codice.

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

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; funzione `GetAt`.

Risultato del comando esterno: Il costruttore restituisce Object:Dictionary. Item, leggi l'indice e Get restituisce il valore; Count — numero di chiavi. ContainsKey/Remove restituisce 1=TRUE o 0=FALSE. Add/Set/Clear ritorno Unit; Keys/Values - nuovo Array. For Each produce record: Key() restituisce la chiave, Value() restituisce il valore.


## Esempi

### Tipi delle chiavi e riserva

```vb
# Tipi delle chiavi e riserva
#
# Dictionary() crea una raccolta chiave → valore. Usare i metodi dell’oggetto restituito. Chiavi
# numeriche e testuali sono distinte; anche "ore" e "Ore" differiscono.
#
# Il costruttore restituisce Object:Dictionary. Item/indice/Get restituiscono valori; Count
# conta le chiavi. ContainsKey/Remove restituiscono 1=TRUE o 0=FALSE. Add/Set/Clear
# restituiscono Unit; Keys/Values, nuovi Array. For Each produce voci: Key() restituisce la
# chiave e Value() il valore.

Option Explicit On
Sub Main()
    # "ore" passa da 5 a 8. La chiave numerica 1 contiene 2, il testo "1" contiene 3. Get("wood",7)
    # restituisce 7 senza inserimento. Main restituisce 8*100+2*10+3+7, Integer 830.

    Var values = Dictionary()
    values.Add("ore", 5)
    values.Set("ore", 8)
    values[1] = 2
    values["1"] = 3
    Return values.Item("ore")*100 + values[1]*10 + values["1"] + values.Get("wood", 7)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- "ore" passa da 5 a 8. La chiave numerica 1 contiene 2, il testo "1" contiene 3. Get("wood",7) restituisce 7 senza inserimento. Main restituisce 8*100+2*10+3+7, Integer 830.

### Voci, copie ed eliminazione

```vb
# Voci, copie ed eliminazione
#
# Dictionary() crea una raccolta chiave → valore. Usare i metodi dell’oggetto restituito. Chiavi
# numeriche e testuali sono distinte; anche "ore" e "Ore" differiscono.
#
# Il costruttore restituisce Object:Dictionary. Item/indice/Get restituiscono valori; Count
# conta le chiavi. ContainsKey/Remove restituiscono 1=TRUE o 0=FALSE. Add/Set/Clear
# restituiscono Unit; Keys/Values, nuovi Array. For Each produce voci: Key() restituisce la
# chiave e Value() il valore.

Option Explicit On
Sub Main()
    # I valori sommano a 5. Keys() permette di eliminare durante lo scorrimento. copied conserva
    # ore=2, snapshot due valori. Dopo Clear Count()=0. Main restituisce 5*100+2*10+2+0, Integer
    # 522.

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

**Spiegazione dei parametri e dell’esecuzione:**

- I valori sommano a 5. Keys() permette di eliminare durante lo scorrimento. copied conserva ore=2, snapshot due valori. Dopo Clear Count()=0. Main restituisce 5*100+2*10+2+0, Integer 522.

### Gestire una chiave duplicata

```vb
# Gestire una chiave duplicata
#
# Dictionary() crea una raccolta chiave → valore. Usare i metodi dell’oggetto restituito. Chiavi
# numeriche e testuali sono distinte; anche "ore" e "Ore" differiscono.
#
# Il costruttore restituisce Object:Dictionary. Item/indice/Get restituiscono valori; Count
# conta le chiavi. ContainsKey/Remove restituiscono 1=TRUE o 0=FALSE. Add/Set/Clear
# restituiscono Unit; Keys/Values, nuovi Array. For Each produce voci: Key() restituisce la
# chiave e Value() il valore.

Option Explicit On
Sub Main()
    # Il primo Add memorizza ore=4. Il secondo con 7 genera un errore; Catch imposta caught=1. ore=4
    # rimane. Main restituisce 4*10+1, Integer 41.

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

**Spiegazione dei parametri e dell’esecuzione:**

- Il primo Add memorizza ore=4. Il secondo con 7 genera un errore; Catch imposta caught=1. ore=4 rimane. Main restituisce 4*10+1, Integer 41.

---

[ru](API-Dictionary) · [en](API-Dictionary-en) · [uk](API-Dictionary-uk) · [de](API-Dictionary-de) · [fr](API-Dictionary-fr) · [it](API-Dictionary-it) · [es](API-Dictionary-es) · [zh-tw](API-Dictionary-zh-tw) · [ja](API-Dictionary-ja) · [ko](API-Dictionary-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

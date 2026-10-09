# List

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

List() crea una raccolta ordinata di lunghezza variabile. Salvare l’oggetto in una variabile: items.Add è un metodo, non un comando globale List.Add.

## Sintassi esatta

```text
List() -> Object
List(source:Any) -> Object
```

## Parametri

- `source` — source: omesso crea una raccolta vuota. List accetta array o List; Dictionary accetta Dictionary. Si copia il contenitore esterno, condividendo i riferimenti annidati.

## Restituisce

Il costruttore restituisce Object:List. Item/indice legge un valore; Count conta gli elementi; IndexOf restituisce una posizione da 0 o -1. Contains/Remove restituiscono 1=TRUE o 0=FALSE. Add/Insert/Set/RemoveAt/Clear restituiscono Unit; ToArray, un nuovo Array.

## Comportamento

- index / key: posizioni List numeriche intere da 0; Insert accetta anche Count(). Le chiavi Dictionary sono testo o numeri finiti. I numeri 1 e 1.0 identificano una chiave; il testo "1" un’altra.
- value: valore Basic inizializzato, anche array o raccolta. Unit non può essere memorizzato. Uguaglianza numerica, testo sensibile alle maiuscole o identità dei riferimenti.
- fallback: Get restituisce questo valore per una chiave assente, senza inserirla. Tutti gli argomenti, inclusa l’espressione fallback, si valutano prima della chiamata.
- Add aggiunge in coda; Insert inserisce prima della posizione; Set/indice sostituisce un elemento esistente; Item/indice lo legge. Remove elimina il primo valore uguale, RemoveAt una posizione, Clear tutto.
- Contains verifica la presenza, IndexOf trova la prima corrispondenza. Indici negativi, frazionari, testuali o fuori intervallo producono un errore intercettabile senza modifiche.
- For Each mantiene l’ordine. ToArray crea una copia superficiale da scorrere quando si modifica la lista originale.
- Modificare durante For Each diretto, anche con Set, genera un errore intercettabile al passo successivo. Try/Finally si conclude correttamente. Le modifiche rifiutate conservano i dati.
- Alias e ByVal condividono la raccolta. Copie e istantanee duplicano solo il contenitore esterno. ByRef indicizzato e assegnazione composta valutano contenitore/chiave una volta; sostituire la variabile non reindirizza la scrittura.
- Sono dati locali dello script: i metodi non spostano oggetti di gioco né usano la rete. Una pila memorizzata come elemento occupa una posizione.

### Funzioni interne: parametri, stato e effettiva implementazione

Vengono analizzati la creazione di List e i metodi tratti dagli esempi. Il costruttore copia l'array di input o lo snapshot List; GetAt viene utilizzato dalle letture indicizzate successive.

#### 1. BasicList

List() crea un elenco ordinato di lunghezza variabile. Salva l'oggetto risultante in una variabile: items.Add è un metodo dell'oggetto; non esiste un comando globale separato List.Add. index / key: la posizione List è un valore numerico intero da 0; Insert consente anche Count(). Tasto Dictionary - testo o numero finale. I numeri 1 e 1.0 sono un tasto, la stringa "1" è un'altra. value: valore inizializzato di Basic, inclusi array e raccolte annidate. Unit non può essere memorizzato. Vengono confrontati i valori numerici, il testo con distinzione tra maiuscole e minuscole o l'identità dei riferimenti a matrice/oggetto. fallback: Get restituisce questo valore se non è presente alcuna chiave, senza aggiungerla. Tutti gli argomenti, inclusa l'espressione fallback, vengono valutati prima che venga chiamato il metodo. Add aggiunge alla fine; Inserti Insert prima della posizione; Set o la voce dell'indice sostituisce un elemento esistente. Item e indice lo leggono. Remove rimuove il primo valore uguale, RemoveAt rimuove l'elemento per posizione, Clear rimuove l'intero contenuto. Contains controlla la presenza, IndexOf cerca la prima corrispondenza. Un indice negativo, frazionario, di testo o fuori dai limiti provoca un errore rilevabile senza modificare l'elenco. For Each mantiene l'ordine dell'elenco. ToArray crea una copia superficiale: esegui l'iterazione se modifichi contemporaneamente l'elenco originale. La modifica della raccolta durante For Each stesso, incluso Set, causa un errore rilevabile nel passaggio successivo. Try/Finally esce correttamente. Una modifica non riuscita conserva i dati originali. Gli alias e gli argomenti ByVal condividono una raccolta comune. Il costruttore di copia e gli snapshot copiano solo il contenitore esterno. ByRef indicizzato e assegnazione composta valutano il contenitore/chiave una volta; la sostituzione di una variabile non reindirizza la scrittura. Si tratta di dati di script locali: i metodi non trasferiscono elementi nel gioco e non accedono alla rete. Uno stack memorizzato da un elemento occupa una posizione nell'elenco.

```csharp
private static InjectionObject BasicList() => new ListObject();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicList`.

#### 2. BasicList

Il metodo `BasicList` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private static InjectionObject BasicList(InjectionValue source) => new ListObject(source);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicList`.

#### 3. ListObject

Il metodo `ListObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal ListObject() : base("List")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Insert", (Action<InjectionValue, InjectionValue>)Insert));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("Contains", (Func<InjectionValue, int>)Contains));
            Register(new NativeSubrutineDefinition("IndexOf", (Func<InjectionValue, int>)IndexOf));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("RemoveAt", (Action<InjectionValue>)RemoveAt));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue[]>)ToArray));
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; funzione `ListObject`.

#### 4. ListObject

Il metodo `ListObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. I rami di errore lanciano StatementFailedException: le condizioni sono fornite nel codice.

```csharp
internal ListObject(InjectionValue source) : this()
        {
            InjectionValue[] values;
            if (source.Kind == InjectionValueKind.Array) values = source.Array;
            else if (source.Object is ListObject list) values = list.Snapshot();
            else throw new StatementFailedException("List(source) requires an array or a List.");
            foreach (var value in values) CollectionArguments.Value(value);
            items.AddRange(values);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; funzione `ListObject`.

#### 5. GetAt

Il metodo `GetAt` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public InjectionValue GetAt(InjectionValue index)
        {
            lock (gate) return items[CollectionArguments.Index(index, items.Count)];
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; funzione `GetAt`.

#### 6. Snapshot

Il metodo `Snapshot` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private InjectionValue[] Snapshot() { lock (gate) return items.ToArray(); }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; funzione `Snapshot`.

Risultato del comando esterno: Il costruttore restituisce Object:List. Item e la lettura dell'indice restituiscono il valore memorizzato. Count - numero di elementi, IndexOf - posizione da 0 o -1. Contains/Remove restituisce 1=TRUE o 0=FALSE. Add/Insert/Set/RemoveAt/Clear ritorno Unit. ToArray - nuovo Array.


## Esempi

### Creare e sommare una lista

```vb
# Creare e sommare una lista
#
# List() crea una raccolta ordinata di lunghezza variabile. Salvare l’oggetto in una variabile:
# items.Add è un metodo, non un comando globale List.Add.
#
# Il costruttore restituisce Object:List. Item/indice legge un valore; Count conta gli elementi;
# IndexOf restituisce una posizione da 0 o -1. Contains/Remove restituiscono 1=TRUE o 0=FALSE.
# Add/Insert/Set/RemoveAt/Clear restituiscono Unit; ToArray, un nuovo Array.

Option Explicit On
Sub Main()
    # Add produce [3,7]; Insert(1,5), [3,5,7]; Set(0,2), [2,5,7]. For Each somma tre valori. Main
    # restituisce Integer 14.

    Var items = List()
    items.Add(3)
    items.Add(7)
    items.Insert(1, 5)
    items.Set(0, 2)
    Var total = 0
    For Each item In items
        total += item
    Next
    Return total
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Add produce [3,7]; Insert(1,5), [3,5,7]; Set(0,2), [2,5,7]. For Each somma tre valori. Main restituisce Integer 14.

### Copie indipendenti

```vb
# Copie indipendenti
#
# List() crea una raccolta ordinata di lunghezza variabile. Salvare l’oggetto in una variabile:
# items.Add è un metodo, non un comando globale List.Add.
#
# Il costruttore restituisce Object:List. Item/indice legge un valore; Count conta gli elementi;
# IndexOf restituisce una posizione da 0 o -1. Contains/Remove restituiscono 1=TRUE o 0=FALSE.
# Add/Insert/Set/RemoveAt/Clear restituiscono Unit; ToArray, un nuovo Array.

Option Explicit On
Sub Main()
    # seed=[4,6]. copied e snapshot conservano questi valori. L’originale diventa [9,6]; Remove(6)
    # restituisce TRUE=1, RemoveAt(0) lo svuota, Clear lo lascia vuoto. Main restituisce
    # 4*100+6*10+1+0, Integer 461.

    Dim seed[1]
    seed[0] = 4
    seed[1] = 6
    Var items = List(seed)
    Var copied = List(items)
    Var snapshot = items.ToArray()
    items[0] = 9
    Var removed = items.Remove(6)
    items.RemoveAt(0)
    items.Clear()
    Return snapshot[0]*100 + copied[1]*10 + removed + items.Count()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- seed=[4,6]. copied e snapshot conservano questi valori. L’originale diventa [9,6]; Remove(6) restituisce TRUE=1, RemoveAt(0) lo svuota, Clear lo lascia vuoto. Main restituisce 4*100+6*10+1+0, Integer 461.

### Ricerca e ByRef

```vb
# Ricerca e ByRef
#
# List() crea una raccolta ordinata di lunghezza variabile. Salvare l’oggetto in una variabile:
# items.Add è un metodo, non un comando globale List.Add.
#
# Il costruttore restituisce Object:List. Item/indice legge un valore; Count conta gli elementi;
# IndexOf restituisce una posizione da 0 o -1. Contains/Remove restituiscono 1=TRUE o 0=FALSE.
# Add/Insert/Set/RemoveAt/Clear restituiscono Unit; ToArray, un nuovo Array.

Option Explicit On
Function NextIndex(ByRef calls)
    calls += 1
    Return 0
End Function
Sub Bump(ByRef value)
    value += 1
End Sub
Sub Main()
    # NextIndex viene eseguito una volta: calls=1, indice 0. Bump cambia 5 in 6. Contains(6)=TRUE,
    # IndexOf(6)=0, Item(0) restituisce 6. Main restituisce Integer 601.

    Var items = List()
    items.Add(5)
    Var calls = 0
    Bump(items[NextIndex(calls)])
    If items.Contains(6) AndAlso items.IndexOf(6) = 0 Then
        Return items.Item(0)*100 + calls
    End If
    Return -1
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- NextIndex viene eseguito una volta: calls=1, indice 0. Bump cambia 5 in 6. Contains(6)=TRUE, IndexOf(6)=0, Item(0) restituisce 6. Main restituisce Integer 601.

---

[ru](API-List) · [en](API-List-en) · [uk](API-List-uk) · [de](API-List-de) · [fr](API-List-fr) · [it](API-List-it) · [es](API-List-es) · [zh-tw](API-List-zh-tw) · [ja](API-List-ja) · [ko](API-List-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

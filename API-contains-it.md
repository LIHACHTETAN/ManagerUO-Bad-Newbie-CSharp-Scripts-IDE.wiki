# contains

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla la presenza di tutti i bit di una maschera, sottostringa o elemento di array a seconda dei tipi di argomenti.

## Sintassi esatta

```text
contains(collection:Any, flag:Any) -> Integer
```

## Parametri

- `collection` — Integer per una maschera di bit, String per una sottostringa o Array per un elemento.
- `flag` — Maschera Integer, sottostringa String o il valore dell'array desiderato, rispettivamente.

## Restituisce

Integer Boolean: 1 - la condizione è soddisfatta, 0 - no. Per la coppia Integer, (collection AND mask)=mask è selezionato, quindi la maschera nulla restituisce sempre 1. Per le stringhe, corrisponde la sottostringa vuota. Array nidificato e Object di riferimento vengono confrontati in base all'identità di riferimento. Eccezione - Structure: valori dello stesso tipo dichiarato con campi uguali sono uguali; i campi Array/Object mantengono le proprie regole di confronto. La ricerca non attraversa gli array nidificati.

## Comportamento

- Il confronto di elementi esterni non modifica la collezione. Integer 1 è uguale a Decimal 1.0, ma la stringa "1" non è uguale a loro.
- Per confrontare il contenuto di due array diversi, scorrere esplicitamente i loro elementi; la stessa forma Array non significa uguaglianza.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Contains

Controlla la presenza di tutti i bit di una maschera, sottostringa o elemento di array a seconda dei tipi di argomenti. Il confronto di elementi esterni non modifica la collezione. Integer 1 è uguale a Decimal 1.0, ma la stringa "1" non è uguale a loro. Per confrontare il contenuto di due array diversi, scorrere esplicitamente i loro elementi; lo stesso aspetto Array non significa uguaglianza.

```csharp
public int Contains(InjectionValue collection, InjectionValue flag)
        {
            if (collection.Kind == InjectionValueKind.Integer && flag.Kind == InjectionValueKind.Integer)
                return (collection.Integer & flag.Integer) == flag.Integer ? 1 : 0;
            if (collection.Kind == InjectionValueKind.String && flag.Kind == InjectionValueKind.String)
                return collection.String.IndexOf(flag.String, StringComparison.Ordinal) >= 0 ? 1 : 0;
            if (collection.Kind == InjectionValueKind.Array)
                return collection.Array.Any(value => value == flag) ? 1 : 0;
            return 0;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Contains`.

Risultato del comando esterno: Integer Boolean: 1 - la condizione è soddisfatta, 0 - no. Per la coppia Integer, (collection AND mask)=mask è selezionato, quindi la maschera nulla restituisce sempre 1. Per le stringhe, corrisponde la sottostringa vuota. Array nidificato e Object di riferimento vengono confrontati in base all'identità di riferimento. Eccezione - Structure: valori dello stesso tipo dichiarato con campi uguali sono uguali; i campi Array/Object mantengono le proprie regole di confronto. La ricerca non attraversa gli array nidificati.


## Esempi

### Controlla la voce dell'elenco

```vb
# Controlla la voce dell'elenco
#
# Controlla la presenza di tutti i bit di una maschera, sottostringa o elemento di array a
# seconda dei tipi di argomenti.
#
# Integer Boolean: 1 - la condizione è soddisfatta, 0 - no. Per la coppia Integer, (collection
# AND mask)=mask è selezionato, quindi la maschera nulla restituisce sempre 1. Per le stringhe,
# corrisponde la sottostringa vuota. Array nidificato e Object di riferimento vengono
# confrontati in base all'identità di riferimento. Eccezione - Structure: valori dello stesso
# tipo dichiarato con campi uguali sono uguali; i campi Array/Object mantengono le proprie
# regole di confronto. La ricerca non attraversa gli array nidificati.

SUB Main()
    # DIM values(1) crea due elementi. Il primo argomento del comando è Array, il secondo è il
    # numero 20.
    # Una partita a livello esterno dà 1; l'indice dell'elemento non viene restituito.

    # DIM values(1) crea due elementi. Il primo argomento del comando è Array, il secondo è il numero 20.
    DIM values(1)
    values[0] = 10
    values[1] = 20
    IF contains(values, 20) THEN
        UO.Print('20 is in the array')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- DIM values(1) crea due elementi. Il primo argomento del comando è Array, il secondo è il numero 20.
- Una partita a livello esterno dà 1; l'indice dell'elemento non viene restituito.

### Non confondere il testo numerico con i numeri

```vb
# Non confondere il testo numerico con i numeri
#
# Controlla la presenza di tutti i bit di una maschera, sottostringa o elemento di array a
# seconda dei tipi di argomenti.
#
# Integer Boolean: 1 - la condizione è soddisfatta, 0 - no. Per la coppia Integer, (collection
# AND mask)=mask è selezionato, quindi la maschera nulla restituisce sempre 1. Per le stringhe,
# corrisponde la sottostringa vuota. Array nidificato e Object di riferimento vengono
# confrontati in base all'identità di riferimento. Eccezione - Structure: valori dello stesso
# tipo dichiarato con campi uguali sono uguali; i campi Array/Object mantengono le proprie
# regole di confronto. La ricerca non attraversa gli array nidificati.

SUB Main()
    # DIM values(0) crea un elemento. La stringa di ricerca "10" differisce nell'aspetto da Integer
    # 10.
    # Risultato 0; Il comando non esegue lo val implicito sulle stringhe.

    # DIM values(0) crea un elemento. La stringa di ricerca "10" differisce nell'aspetto da Integer 10.
    DIM values(0)
    values[0] = 10
    UO.Print(STR(contains(values, '10')))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- DIM values(0) crea un elemento. La stringa di ricerca "10" differisce nell'aspetto da Integer 10.
- Risultato 0; Il comando non esegue lo val implicito sulle stringhe.

### Controlla il riferimento all'array nidificato

```vb
# Controlla il riferimento all'array nidificato
#
# Controlla la presenza di tutti i bit di una maschera, sottostringa o elemento di array a
# seconda dei tipi di argomenti.
#
# Integer Boolean: 1 - la condizione è soddisfatta, 0 - no. Per la coppia Integer, (collection
# AND mask)=mask è selezionato, quindi la maschera nulla restituisce sempre 1. Per le stringhe,
# corrisponde la sottostringa vuota. Array nidificato e Object di riferimento vengono
# confrontati in base all'identità di riferimento. Eccezione - Structure: valori dello stesso
# tipo dichiarato con campi uguali sono uguali; i campi Array/Object mantengono le proprie
# regole di confronto. La ricerca non attraversa gli array nidificati.

SUB Main()
    # outer[0] contiene lo stesso array child; entrambi i DIM definiscono un unico indice 0.
    # Risultato 1. Un altro array creato separatamente con gli stessi numeri produrrebbe 0.

    # outer[0] contiene lo stesso array child; entrambi i DIM definiscono un unico indice 0.
    DIM child(0)
    DIM outer(0)
    outer[0] = child
    UO.Print(STR(contains(outer, child)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- outer[0] contiene lo stesso array child; entrambi i DIM definiscono un unico indice 0.
- Risultato 1. Un altro array creato separatamente con gli stessi numeri produrrebbe 0.

### Controllare il bit impostato

```vb
# Controllare il bit impostato
#
# Controlla la presenza di tutti i bit di una maschera, sottostringa o elemento di array a
# seconda dei tipi di argomenti.
#
# Integer Boolean: 1 - la condizione è soddisfatta, 0 - no. Per la coppia Integer, (collection
# AND mask)=mask è selezionato, quindi la maschera nulla restituisce sempre 1. Per le stringhe,
# corrisponde la sottostringa vuota. Array nidificato e Object di riferimento vengono
# confrontati in base all'identità di riferimento. Eccezione - Structure: valori dello stesso
# tipo dichiarato con campi uguali sono uguali; i campi Array/Object mantengono le proprie
# regole di confronto. La ricerca non attraversa gli array nidificati.

SUB Main()
    # 7 ha i bit 1,2,4; la maschera 3 richiede i bit 1 e 2 contemporaneamente.
    # Risultato 1. Questo non è un AND logico di due numeri veri.

    # 7 ha i bit 1,2,4; la maschera 3 richiede i bit 1 e 2 contemporaneamente.
    UO.Print(STR(contains(7, 3)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 7 ha i bit 1,2,4; la maschera 3 richiede i bit 1 e 2 contemporaneamente.
- Risultato 1. Questo non è un AND logico di due numeri veri.

### Trova parte di una stringa

```vb
# Trova parte di una stringa
#
# Controlla la presenza di tutti i bit di una maschera, sottostringa o elemento di array a
# seconda dei tipi di argomenti.
#
# Integer Boolean: 1 - la condizione è soddisfatta, 0 - no. Per la coppia Integer, (collection
# AND mask)=mask è selezionato, quindi la maschera nulla restituisce sempre 1. Per le stringhe,
# corrisponde la sottostringa vuota. Array nidificato e Object di riferimento vengono
# confrontati in base all'identità di riferimento. Eccezione - Structure: valori dello stesso
# tipo dichiarato con campi uguali sono uguali; i campi Array/Object mantengono le proprie
# regole di confronto. La ricerca non attraversa gli array nidificati.

SUB Main()
    # Entrambi gli argomenti sono String, quindi viene cercata la sottostringa esatta.
    # Risultato 1; la ricerca distingue tra maiuscole e minuscole e non restituisce la posizione.

    # Entrambi gli argomenti sono String, quindi viene cercata la sottostringa esatta.
    UO.Print(STR(contains('Iron ore', 'ore')))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Entrambi gli argomenti sono String, quindi viene cercata la sottostringa esatta.
- Risultato 1; la ricerca distingue tra maiuscole e minuscole e non restituisce la posizione.

---

[ru](API-contains) · [en](API-contains-en) · [uk](API-contains-uk) · [de](API-contains-de) · [fr](API-contains-fr) · [it](API-contains-it) · [es](API-contains-es) · [zh-tw](API-contains-zh-tw) · [ja](API-contains-ja) · [ko](API-contains-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

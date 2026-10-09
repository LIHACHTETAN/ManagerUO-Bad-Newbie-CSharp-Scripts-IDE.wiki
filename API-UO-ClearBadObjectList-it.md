# UO.ClearBadObjectList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove tutte le regole type/hue/radius aggiunte da SetBadObject nell'attuale runtime.

## Sintassi esatta

```text
UO.ClearBadObjectList() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.

## Comportamento

- Non ci sono parametri. Chiamare di nuovo quando la lista è vuota è sicuro.
- Non pulisce SetBadLocation né rimuove le ostruzioni naturali. Una nuova richiesta di movimento o percorso utilizza l'elenco deselezionato; il percorso precedentemente avviato salva la propria istantanea.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Rimuove tutte le regole type/hue/radius aggiunte da SetBadObject nell'attuale runtime. Lo stato di `BadObjects` viene letto o modificato. Non ci sono parametri. Chiamare di nuovo quando la lista è vuota è sicuro. Non pulisce SetBadLocation né rimuove le ostruzioni naturali. Una nuova richiesta di movimento o percorso utilizza l'elenco deselezionato; il percorso precedentemente avviato salva la propria istantanea.

```csharp
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Risultato del comando esterno: Unit - nessun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.


## Esempi

### Reimposta le regole degli articoli

```vb
# Reimposta le regole degli articoli
#
# Rimuove tutte le regole type/hue/radius aggiunte da SetBadObject nell'attuale runtime.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è
# true/false e non il numero di passi.

SUB Main()
    # Non ci sono argomenti; la chiamata viene registrata su una linea separata.
    # Non c'è nessun risultato true/false e non c'è nessun numero di regole cancellate.

    # Non ci sono argomenti; la chiamata viene registrata su una linea separata.
    UO.ClearBadObjectList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti; la chiamata viene registrata su una linea separata.
- Non c'è nessun risultato true/false e non c'è nessun numero di regole cancellate.

### Sostituisci set di regole

```vb
# Sostituisci set di regole
#
# Rimuove tutte le regole type/hue/radius aggiunte da SetBadObject nell'attuale runtime.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è
# true/false e non il numero di passi.

SUB Main()
    # Dopo la cancellazione, viene aggiunto solo type=0x398C di qualsiasi colore.
    # Radius=2 elimina il quadrato 5×5 attorno agli oggetti adatti nel percorso successivo.

    # Dopo la cancellazione, viene aggiunto solo type=0x398C di qualsiasi colore.
    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, -1, 2)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Dopo la cancellazione, viene aggiunto solo type=0x398C di qualsiasi colore.
- Radius=2 elimina il quadrato 5×5 attorno agli oggetti adatti nel percorso successivo.

### Ricalcolare il percorso dopo aver reimpostato completamente le restrizioni dell'applicazione

```vb
# Ricalcolare il percorso dopo aver reimpostato completamente le restrizioni dell'applicazione
#
# Rimuove tutte le regole type/hue/radius aggiunte da SetBadObject nell'attuale runtime.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è
# true/false e non il numero di passi.

SUB Main()
    # Le due liste sono indipendenti: entrambi i comandi vengono chiamati per resettarle entrambe.
    # I tre quadrati a est sono un esempio di bersaglio. La transitabilità della mappa, l'altitudine
    # e il limite di ricerca vengono preservati; un array vuoto è ancora un risultato valido.

    # Le due liste sono indipendenti: entrambi i comandi vengono chiamati per resettarle entrambe.
    UO.ClearBadObjectList()
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le due liste sono indipendenti: entrambi i comandi vengono chiamati per resettarle entrambe.
- I tre quadrati a est sono un esempio di bersaglio. La transitabilità della mappa, l'altitudine e il limite di ricerca vengono preservati; un array vuoto è ancora un risultato valido.

---

[ru](API-UO-ClearBadObjectList) · [en](API-UO-ClearBadObjectList-en) · [uk](API-UO-ClearBadObjectList-uk) · [de](API-UO-ClearBadObjectList-de) · [fr](API-UO-ClearBadObjectList-fr) · [it](API-UO-ClearBadObjectList-it) · [es](API-UO-ClearBadObjectList-es) · [zh-tw](API-UO-ClearBadObjectList-zh-tw) · [ja](API-UO-ClearBadObjectList-ja) · [ko](API-UO-ClearBadObjectList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

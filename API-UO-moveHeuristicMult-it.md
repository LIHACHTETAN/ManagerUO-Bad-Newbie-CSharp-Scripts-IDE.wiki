# UO.moveHeuristicMult

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Moltiplicatore euristico Pathfinder in percentuale.

## Sintassi esatta

```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```

## Parametri

- `value` — Nuovo valore facoltativo. Il numero intero >=0 viene conservato; prima di cercare almeno 1. Il valore 100 corrisponde alla stima abituale; >100 potrebbe preferire una ricerca più rapida senza garanzia di costo minimo. Quando Optimized=FALSE, viene utilizzato 1.

## Restituisce

Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.

## Comportamento

- L'impostazione è memorizzata nello stato runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.
- La restituzione del valore originale viene mostrata per il completamento normale. Dopo un arresto anomalo, le seguenti righe di ripristino non vengono eseguite.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Moltiplicatore euristico Pathfinder in percentuale.

Moduli registrati:
```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```

L'impostazione è memorizzata nello stato runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.

Frammento testato C#:
```csharp
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.


## Esempi

### Leggi l'impostazione

```vb
# Leggi l'impostazione
#
# Moltiplicatore euristico Pathfinder in percentuale.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # Non ci sono argomenti, lo stato non cambia.
    # value è il valore numerico di questa impostazione.

    VAR value = UO.moveHeuristicMult()
    UO.Print(STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti, lo stato non cambia.
- value è il valore numerico di questa impostazione.

### Imposta un valore esplicito

```vb
# Imposta un valore esplicito
#
# Moltiplicatore euristico Pathfinder in percentuale.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # value=100. Il numero intero >=0 viene conservato; prima di cercare almeno 1. Il valore 100 corrisponde al solito
    # valutazione; >100 potrebbe preferire una ricerca più rapida senza garanzia di costo minimo. Quando
    # Optimized=FALSE è utilizzato da 1.
    # applied mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

    VAR applied = UO.moveHeuristicMult(100)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value=100. Il numero intero >=0 viene conservato; prima di cercare almeno 1. Il valore 100 corrisponde alla stima abituale; >100 potrebbe preferire una ricerca più rapida senza garanzia di costo minimo. Quando Optimized=FALSE, viene utilizzato 1.
- applied mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

### Applicare a una sezione dello script

```vb
# Applicare a una sezione dello script
#
# Moltiplicatore euristico Pathfinder in percentuale.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # previous memorizza l'impostazione originale; NewMoveXY è limitato a 3000 ms.
    # L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

    VAR previous = UO.moveHeuristicMult()
    UO.moveHeuristicMult(100)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveHeuristicMult(previous)
    UO.Print(STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- previous memorizza l'impostazione originale; NewMoveXY è limitato a 3000 ms.
- L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

---

[ru](API-UO-moveHeuristicMult) · [en](API-UO-moveHeuristicMult-en) · [uk](API-UO-moveHeuristicMult-uk) · [de](API-UO-moveHeuristicMult-de) · [fr](API-UO-moveHeuristicMult-fr) · [it](API-UO-moveHeuristicMult-it) · [es](API-UO-moveHeuristicMult-es) · [zh-tw](API-UO-moveHeuristicMult-zh-tw) · [ja](API-UO-moveHeuristicMult-ja) · [ko](API-UO-moveHeuristicMult-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

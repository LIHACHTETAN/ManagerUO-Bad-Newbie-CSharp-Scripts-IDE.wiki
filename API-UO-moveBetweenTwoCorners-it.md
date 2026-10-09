# UO.moveBetweenTwoCorners

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Risoluzione diagonale con due quadrati laterali bloccati.

## Sintassi esatta

```text
UO.moveBetweenTwoCorners() -> Any
UO.moveBetweenTwoCorners(value:Any) -> Any
```

## Parametri

- `value` — Nuovo valore facoltativo. 0 proibisce, diverso da zero diventa 1. Il server può rifiutare tale passaggio indipendentemente dalla configurazione del client.

## Restituisce

Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.

## Comportamento

- L'impostazione è memorizzata nello stato runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.
- La restituzione del valore originale viene mostrata per il completamento normale. Dopo un arresto anomalo, le seguenti righe di ripristino non vengono eseguite.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Risoluzione diagonale con due quadrati laterali bloccati.

Moduli registrati:
```text
UO.moveBetweenTwoCorners() -> Any
UO.moveBetweenTwoCorners(value:Any) -> Any
```

L'impostazione è memorizzata nello stato runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.

Frammento testato C#:
```csharp
case "movebetweentwocorners":
                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.


## Esempi

### Leggi l'impostazione

```vb
# Leggi l'impostazione
#
# Risoluzione diagonale con due quadrati laterali bloccati.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # Non ci sono argomenti, lo stato non cambia.
    # value è il valore numerico di questa impostazione.

    VAR value = UO.moveBetweenTwoCorners()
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
# Risoluzione diagonale con due quadrati laterali bloccati.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # value=0. 0 proibisce, diverso da zero diventa 1. Il server può rifiutare tale passaggio a prescindere
    # dalle impostazioni del cliente.
    # applied mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

    VAR applied = UO.moveBetweenTwoCorners(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value=0. 0 proibisce, diverso da zero diventa 1. Il server può rifiutare tale passaggio indipendentemente dalla configurazione del client.
- applied mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

### Applicare a una sezione dello script

```vb
# Applicare a una sezione dello script
#
# Risoluzione diagonale con due quadrati laterali bloccati.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # previous memorizza l'impostazione originale; NewMoveXY è limitato a 3000 ms.
    # L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

    VAR previous = UO.moveBetweenTwoCorners()
    UO.moveBetweenTwoCorners(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveBetweenTwoCorners(previous)
    UO.Print(STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- previous memorizza l'impostazione originale; NewMoveXY è limitato a 3000 ms.
- L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

---

[ru](API-UO-moveBetweenTwoCorners) · [en](API-UO-moveBetweenTwoCorners-en) · [uk](API-UO-moveBetweenTwoCorners-uk) · [de](API-UO-moveBetweenTwoCorners-de) · [fr](API-UO-moveBetweenTwoCorners-fr) · [it](API-UO-moveBetweenTwoCorners-it) · [es](API-UO-moveBetweenTwoCorners-es) · [zh-tw](API-UO-moveBetweenTwoCorners-zh-tw) · [ja](API-UO-moveBetweenTwoCorners-ja) · [ko](API-UO-moveBetweenTwoCorners-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

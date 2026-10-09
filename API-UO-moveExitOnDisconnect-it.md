# UO.moveExitOnDisconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Arresta/rifiuta il movimento quando la connessione viene interrotta.

## Sintassi esatta

```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```

## Parametri

- `value` — Nuovo valore facoltativo. 0 si spegne, il diverso da zero diventa 1. La disabilitazione della verifica ti impedisce di spostarti sul server senza una connessione.

## Restituisce

Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.

## Comportamento

- L'impostazione è memorizzata nello stato runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.
- La restituzione del valore originale viene mostrata per il completamento normale. Dopo un arresto anomalo, le seguenti righe di ripristino non vengono eseguite.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Arresta/rifiuta il movimento quando la connessione viene interrotta.

Moduli registrati:
```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```

L'impostazione è memorizzata nello stato runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.

Frammento testato C#:
```csharp
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.


## Esempi

### Leggi l'impostazione

```vb
# Leggi l'impostazione
#
# Arresta/rifiuta il movimento quando la connessione viene interrotta.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # Non ci sono argomenti, lo stato non cambia.
    # value è il valore numerico di questa impostazione.

    VAR value = UO.moveExitOnDisconnect()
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
# Arresta/rifiuta il movimento quando la connessione viene interrotta.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # value=1. 0 si spegne, il diverso da zero diventa 1. Disabilitare il controllo ti impedisce di andare avanti
    # server senza connessione.
    # applied mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

    VAR applied = UO.moveExitOnDisconnect(1)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value=1. 0 si spegne, il diverso da zero diventa 1. La disabilitazione della verifica ti impedisce di spostarti sul server senza una connessione.
- applied mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

### Applicare a una sezione dello script

```vb
# Applicare a una sezione dello script
#
# Arresta/rifiuta il movimento quando la connessione viene interrotta.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # previous memorizza l'impostazione originale; NewMoveXY è limitato a 3000 ms.
    # L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

    VAR previous = UO.moveExitOnDisconnect()
    UO.moveExitOnDisconnect(1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveExitOnDisconnect(previous)
    UO.Print(STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- previous memorizza l'impostazione originale; NewMoveXY è limitato a 3000 ms.
- L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

---

[ru](API-UO-moveExitOnDisconnect) · [en](API-UO-moveExitOnDisconnect-en) · [uk](API-UO-moveExitOnDisconnect-uk) · [de](API-UO-moveExitOnDisconnect-de) · [fr](API-UO-moveExitOnDisconnect-fr) · [it](API-UO-moveExitOnDisconnect-it) · [es](API-UO-moveExitOnDisconnect-es) · [zh-tw](API-UO-moveExitOnDisconnect-zh-tw) · [ja](API-UO-moveExitOnDisconnect-ja) · [ko](API-UO-moveExitOnDisconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

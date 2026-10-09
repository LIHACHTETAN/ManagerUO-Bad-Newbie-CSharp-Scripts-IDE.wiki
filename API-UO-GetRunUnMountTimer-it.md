# UO.GetRunUnMountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modalità: corsa a piedi. Legge l’intervallo configurato fra i passi in millisecondi. Conservarlo prima di rallentare temporaneamente.

## Sintassi esatta

```text
UO.GetRunUnMountTimer() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer: 200..2000 ms, valore iniziale 200. Ritardo configurato, non Boolean, ping, FPS, serial o tempo misurato di risposta del server. Nessun argomento.

## Comportamento

- Cambia solo questa modalità; le altre tre hanno timer separati. La chiamata non muove il personaggio, non lo fa salire in sella e non seleziona cammino o corsa.
- L’impostazione è condivisa fra movimento manuale, percorsi della mappa e script del client. Salvare e ripristinare una modifica temporanea; evitare modifiche concorrenti da più procedure.
- Anche la modalità di velocità del server e il volo influenzano la modalità di movimento. Ostacoli, rotazioni, conferme e ritardi di rete possono aumentare il tempo. I fotogrammi saltati non causano raffiche accelerate di recupero.

### Funzioni interne: dalla chiamata al risultato

Modalità: corsa a piedi. Legge l’intervallo configurato fra i passi in millisecondi. Conservarlo prima di rallentare temporaneamente.

#### 1. ExecuteClientApiCompatibility

state.RunUnmountTimer

Legge la proprietà di stato corrispondente senza pacchetti o attese. Anche il ripristino dello stato impone il minimo.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

PlayerMobile.Walk controlla intervallo, limite della coda e prossimo istante consentito. Aumentare gli FPS non accorcia l’intervallo. La sola impostazione non invia pacchetti di movimento.


## Esempi

### Leggere l’intervallo

```vb
# Leggere l’intervallo
#
# Modalità: corsa a piedi. Legge l’intervallo configurato fra i passi in millisecondi.
# Conservarlo prima di rallentare temporaneamente.
#
# Integer: 200..2000 ms, valore iniziale 200. Ritardo configurato, non Boolean, ping, FPS,
# serial o tempo misurato di risposta del server. Nessun argomento.

SUB Main()
    # Nessun argomento. delayMs contiene solo l’intervallo di questa modalità.

    # Nessun argomento. delayMs contiene solo l’intervallo di questa modalità.
    VAR delayMs = UO.GetRunUnmountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessun argomento. delayMs contiene solo l’intervallo di questa modalità.

### Stimare cinque passi

```vb
# Stimare cinque passi
#
# Modalità: corsa a piedi. Legge l’intervallo configurato fra i passi in millisecondi.
# Conservarlo prima di rallentare temporaneamente.
#
# Integer: 200..2000 ms, valore iniziale 200. Ritardo configurato, non Boolean, ping, FPS,
# serial o tempo misurato di risposta del server. Nessun argomento.

SUB Main()
    # steps=5 è una variabile locale dell’esempio. Il prodotto stima il contributo dei ritardi, non
    # un arrivo garantito o il timeout del percorso.

    # steps=5 è una variabile locale dell’esempio. Il prodotto stima il contributo dei ritardi, non un arrivo garantito o il timeout del percorso.
    VAR steps = 5
    VAR delayMs = UO.GetRunUnmountTimer()
    VAR estimateMs = steps * delayMs
    UO.Print(CStr(estimateMs))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- steps=5 è una variabile locale dell’esempio. Il prodotto stima il contributo dei ritardi, non un arrivo garantito o il timeout del percorso.

### Ripristinare la velocità standard

```vb
# Ripristinare la velocità standard
#
# Modalità: corsa a piedi. Legge l’intervallo configurato fra i passi in millisecondi.
# Conservarlo prima di rallentare temporaneamente.
#
# Integer: 200..2000 ms, valore iniziale 200. Ritardo configurato, non Boolean, ping, FPS,
# serial o tempo misurato di risposta del server. Nessun argomento.

SUB Main()
    # Value=200 ms ripristina questa modalità senza avviare percorsi o modificare le altre.

    # Value=200 ms ripristina questa modalità senza avviare percorsi o modificare le altre.
    VAR previous = UO.GetRunUnmountTimer()
    IF previous > 200 THEN
        UO.SetRunUnmountTimer(200)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Value=200 ms ripristina questa modalità senza avviare percorsi o modificare le altre.

---

[ru](API-UO-GetRunUnMountTimer) · [en](API-UO-GetRunUnMountTimer-en) · [uk](API-UO-GetRunUnMountTimer-uk) · [de](API-UO-GetRunUnMountTimer-de) · [fr](API-UO-GetRunUnMountTimer-fr) · [it](API-UO-GetRunUnMountTimer-it) · [es](API-UO-GetRunUnMountTimer-es) · [zh-tw](API-UO-GetRunUnMountTimer-zh-tw) · [ja](API-UO-GetRunUnMountTimer-ja) · [ko](API-UO-GetRunUnMountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

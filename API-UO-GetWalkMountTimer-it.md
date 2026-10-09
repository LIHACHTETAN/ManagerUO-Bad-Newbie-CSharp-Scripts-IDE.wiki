# UO.GetWalkMountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modalità: cammino in sella. Legge l’intervallo configurato fra i passi in millisecondi. Conservarlo prima di rallentare temporaneamente.

## Sintassi esatta

```text
UO.GetWalkMountTimer() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer: 200..2000 ms, valore iniziale 200. Ritardo configurato, non Boolean, ping, FPS, serial o tempo misurato di risposta del server. Nessun argomento.

## Comportamento

- Cambia solo questa modalità; le altre tre hanno timer separati. La chiamata non muove il personaggio, non lo fa salire in sella e non seleziona cammino o corsa.
- L’impostazione è condivisa fra movimento manuale, percorsi della mappa e script del client. Salvare e ripristinare una modifica temporanea; evitare modifiche concorrenti da più procedure.
- Anche la modalità di velocità del server e il volo influenzano la modalità di movimento. Ostacoli, rotazioni, conferme e ritardi di rete possono aumentare il tempo. I fotogrammi saltati non causano raffiche accelerate di recupero.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

Modalità: cammino in sella. Legge l’intervallo configurato fra i passi in millisecondi. Conservarlo prima di rallentare temporaneamente.

#### 1. ExecuteClientApiCompatibility

state.WalkMountTimer

Legge la proprietà di stato corrispondente senza pacchetti o attese. Anche il ripristino dello stato impone il minimo.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

PlayerMobile.Walk controlla intervallo, limite della coda e prossimo istante consentito. Aumentare gli FPS non accorcia l’intervallo. La sola impostazione non invia pacchetti di movimento.


## Esempi

### Leggere l’intervallo

```vb
# Leggere l’intervallo
#
# Modalità: cammino in sella. Legge l’intervallo configurato fra i passi in millisecondi.
# Conservarlo prima di rallentare temporaneamente.
#
# Integer: 200..2000 ms, valore iniziale 200. Ritardo configurato, non Boolean, ping, FPS,
# serial o tempo misurato di risposta del server. Nessun argomento.

SUB Main()
    # Nessun argomento. delayMs contiene solo l’intervallo di questa modalità.

    # Nessun argomento. delayMs contiene solo l’intervallo di questa modalità.
    VAR delayMs = UO.GetWalkMountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessun argomento. delayMs contiene solo l’intervallo di questa modalità.

### Stimare cinque passi

```vb
# Stimare cinque passi
#
# Modalità: cammino in sella. Legge l’intervallo configurato fra i passi in millisecondi.
# Conservarlo prima di rallentare temporaneamente.
#
# Integer: 200..2000 ms, valore iniziale 200. Ritardo configurato, non Boolean, ping, FPS,
# serial o tempo misurato di risposta del server. Nessun argomento.

SUB Main()
    # steps=5 è una variabile locale dell’esempio. Il prodotto stima il contributo dei ritardi, non
    # un arrivo garantito o il timeout del percorso.

    # steps=5 è una variabile locale dell’esempio. Il prodotto stima il contributo dei ritardi, non un arrivo garantito o il timeout del percorso.
    VAR steps = 5
    VAR delayMs = UO.GetWalkMountTimer()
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
# Modalità: cammino in sella. Legge l’intervallo configurato fra i passi in millisecondi.
# Conservarlo prima di rallentare temporaneamente.
#
# Integer: 200..2000 ms, valore iniziale 200. Ritardo configurato, non Boolean, ping, FPS,
# serial o tempo misurato di risposta del server. Nessun argomento.

SUB Main()
    # Value=200 ms ripristina questa modalità senza avviare percorsi o modificare le altre.

    # Value=200 ms ripristina questa modalità senza avviare percorsi o modificare le altre.
    VAR previous = UO.GetWalkMountTimer()
    IF previous > 200 THEN
        UO.SetWalkMountTimer(200)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Value=200 ms ripristina questa modalità senza avviare percorsi o modificare le altre.

---

[ru](API-UO-GetWalkMountTimer) · [en](API-UO-GetWalkMountTimer-en) · [uk](API-UO-GetWalkMountTimer-uk) · [de](API-UO-GetWalkMountTimer-de) · [fr](API-UO-GetWalkMountTimer-fr) · [it](API-UO-GetWalkMountTimer-it) · [es](API-UO-GetWalkMountTimer-es) · [zh-tw](API-UO-GetWalkMountTimer-zh-tw) · [ja](API-UO-GetWalkMountTimer-ja) · [ko](API-UO-GetWalkMountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

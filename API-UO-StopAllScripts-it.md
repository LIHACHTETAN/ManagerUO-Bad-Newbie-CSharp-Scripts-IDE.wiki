# UO.StopAllScripts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Arresta tutte le esecuzioni Basic della sessione, incluso lo script chiamante.

## Sintassi esatta

```text
UO.StopAllScripts() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

## Comportamento

- Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.
- Nessun argomento. Annulla esecuzioni attive e in pausa, avvii preparati e riavvii in coda. Anche il chiamante viene annullato: salvare i dati necessari prima della chiamata. Non interessa altri profili o processi.

### Funzioni interne: dalla chiamata al risultato

Sono metodi C# reali. FindNamedRun/FindFileRun sono normali funzioni Basic, definite completamente negli esempi.

#### 1. ExecuteClientApiCompatibility

Il dispatcher converte l’indice in Integer e il nome in String, chiama il ponte e restituisce Unit.

Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. StopAllScripts

Il ponte inoltra l’azione al gestore delle esecuzioni di questa sessione.

Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `StopAllScripts`.

#### 3. StopAll

Nessun argomento. Annulla esecuzioni attive e in pausa, avvii preparati e riavvii in coda. Anche il chiamante viene annullato: salvare i dati necessari prima della chiamata. Non interessa altri profili o processi.

Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `StopAll`.

#### 4. TerminateProcedures

TerminateProcedures("all") annulla esecuzioni e avvii preparati senza un Disconnect di rete.

Nessun argomento. Annulla esecuzioni attive e in pausa, avvii preparati e riavvii in coda. Anche il chiamante viene annullato: salvare i dati necessari prima della chiamata. Non interessa altri profili o processi.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `TerminateProcedures`.

Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.


## Esempi

### Arresto immediato di tutto

```vb
# Arresto immediato di tutto
#
# Arresta tutte le esecuzioni Basic della sessione, incluso lo script chiamante.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # Le parentesi sono vuote. Salvare prima i dati necessari: anche il controller si fermerà.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    UO.StopAllScripts()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le parentesi sono vuote. Salvare prima i dati necessari: anche il controller si fermerà.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

### Arrestarsi alla morte del personaggio

```vb
# Arrestarsi alla morte del personaggio
#
# Arresta tutte le esecuzioni Basic della sessione, incluso lo script chiamante.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # Connected verifica l’ingresso nel mondo, Dead la morte. Le due condizioni vengono controllate
    # una sola volta.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    If UO.Connected() Then
        If UO.Dead() Then
            UO.StopAllScripts()
        End If
    End If
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Connected verifica l’ingresso nel mondo, Dead la morte. Le due condizioni vengono controllate una sola volta.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

### Arrestarsi dopo cinque secondi

```vb
# Arrestarsi dopo cinque secondi
#
# Arresta tutte le esecuzioni Basic della sessione, incluso lo script chiamante.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # 5000 è la durata di Wait in millisecondi, non un parametro di StopAllScripts. Una pausa del
    # controller può ritardare l’azione: non è un timer indipendente.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    Dim delayMs = 5000
    UO.Wait(delayMs)
    UO.StopAllScripts()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 5000 è la durata di Wait in millisecondi, non un parametro di StopAllScripts. Una pausa del controller può ritardare l’azione: non è un timer indipendente.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

---

[ru](API-UO-StopAllScripts) · [en](API-UO-StopAllScripts-en) · [uk](API-UO-StopAllScripts-uk) · [de](API-UO-StopAllScripts-de) · [fr](API-UO-StopAllScripts-fr) · [it](API-UO-StopAllScripts-it) · [es](API-UO-StopAllScripts-es) · [zh-tw](API-UO-StopAllScripts-zh-tw) · [ja](API-UO-StopAllScripts-ja) · [ko](API-UO-StopAllScripts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

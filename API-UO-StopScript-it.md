# UO.StopScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede l’annullamento di un’esecuzione attiva, anche in pausa. Serve a terminarla, non a sospenderla temporaneamente.

## Sintassi esatta

```text
UO.StopScript(ScriptIndex:Any) -> Unit
```

## Parametri

- `ScriptIndex` — ScriptIndex è obbligatorio: indice corrente ottenuto da GetScriptsList, a partire da 0, poi 1, 2… Non è un serial, un percorso o il risultato di StartScript. Indici negativi o inesistenti non modificano nulla.

## Restituisce

Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

## Comportamento

- Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.
- Annullamento cooperativo: risveglia l’attesa di pausa e viene controllato dal motore. Le azioni già inviate al server non vengono annullate. L’esecuzione esce subito dall’elenco attivo, anche se la pulizia continua. Il vecchio indice può già identificare un’altra esecuzione.

### Funzioni interne: dalla chiamata al risultato

Sono metodi C# reali. FindNamedRun/FindFileRun sono normali funzioni Basic, definite completamente negli esempi.

#### 1. ExecuteClientApiCompatibility

Il dispatcher converte l’indice in Integer e il nome in String, chiama il ponte e restituisce Unit.

Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. StopScript

Il ponte inoltra l’azione al gestore delle esecuzioni di questa sessione.

Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `StopScript`.

#### 3. StopScript

Annullamento cooperativo: risveglia l’attesa di pausa e viene controllato dal motore. Le azioni già inviate al server non vengono annullate. L’esecuzione esce subito dall’elenco attivo, anche se la pulizia continua. Il vecchio indice può già identificare un’altra esecuzione.

Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `StopScript`.

#### 4. TryStop

TryStop richiede l’annullamento e apre PauseGate per consentire la chiusura del worker in pausa.

Annullamento cooperativo: risveglia l’attesa di pausa e viene controllato dal motore. Le azioni già inviate al server non vengono annullate. L’esecuzione esce subito dall’elenco attivo, anche se la pulizia continua. Il vecchio indice può già identificare un’altra esecuzione.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `TryStop`.

Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.


## Esempi

### Arrestare una procedura

```vb
# Arrestare una procedura
#
# Richiede l’annullamento di un’esecuzione attiva, anche in pausa. Serve a terminarla, non a
# sospenderla temporaneamente.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # MineOre identifica l’esecuzione. -1 non viene passato e il vecchio indice non viene
    # riutilizzato dopo StopScript.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.StopScript(index)
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Spiegazione dei parametri e dell’esecuzione:**

- MineOre identifica l’esecuzione. -1 non viene passato e il vecchio indice non viene riutilizzato dopo StopScript.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

### Annullare un worker in pausa

```vb
# Annullare un worker in pausa
#
# Richiede l’annullamento di un’esecuzione attiva, anche in pausa. Serve a terminarla, non a
# sospenderla temporaneamente.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # Lo stato 2 indica la pausa. StopScript termina l’esecuzione invece di riprenderla; le altre
    # attività continuano.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 2 Then
            UO.StopScript(index)
        End If
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Spiegazione dei parametri e dell’esecuzione:**

- Lo stato 2 indica la pausa. StopScript termina l’esecuzione invece di riprenderla; le altre attività continuano.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

### Arrestare in base al file

```vb
# Arrestare in base al file
#
# Richiede l’annullamento di un’esecuzione attiva, anche in pausa. Serve a terminarla, non a
# sospenderla temporaneamente.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # Il percorso assoluto seleziona la prima esecuzione attiva. Non elimina il file né arresta
    # tutte le sue procedure.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.StopScript(index)
    End If
END SUB

Function FindFileRun(wantedPath) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If LCase(Replace(UO.GetScriptPath(index), Chr(92), "/")) = LCase(Replace(wantedPath, Chr(92), "/")) Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il percorso assoluto seleziona la prima esecuzione attiva. Non elimina il file né arresta tutte le sue procedure.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

---

[ru](API-UO-StopScript) · [en](API-UO-StopScript-en) · [uk](API-UO-StopScript-uk) · [de](API-UO-StopScript-de) · [fr](API-UO-StopScript-fr) · [it](API-UO-StopScript-it) · [es](API-UO-StopScript-es) · [zh-tw](API-UO-StopScript-zh-tw) · [ja](API-UO-StopScript-ja) · [ko](API-UO-StopScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

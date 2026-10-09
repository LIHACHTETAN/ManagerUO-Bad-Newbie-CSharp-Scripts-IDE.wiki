# UO.PauseResumeScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Alterna la pausa manuale di un’esecuzione attiva conservandone lo stato.

## Sintassi esatta

```text
UO.PauseResumeScript(ScriptIndex:Any) -> Unit
```

## Parametri

- `ScriptIndex` — ScriptIndex è obbligatorio: indice corrente ottenuto da GetScriptsList, a partire da 0, poi 1, 2… Non è un serial, un percorso o il risultato di StartScript. Indici negativi o inesistenti non modificano nulla.

## Restituisce

Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

## Comportamento

- Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.
- Alterna il flag manuale; non significa sempre riprendere. Pausa manuale e pausa per disconnessione sono indipendenti: la prima non rimuove la seconda. Lo stato 2 non ne indica la causa. Uno script che sospende se stesso non può raggiungere la propria ripresa: usare IDE, gestore o un altro script.

### Funzioni interne: dalla chiamata al risultato

Sono metodi C# reali. FindNamedRun/FindFileRun sono normali funzioni Basic, definite completamente negli esempi.

#### 1. ExecuteClientApiCompatibility

Il dispatcher converte l’indice in Integer e il nome in String, chiama il ponte e restituisce Unit.

Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PauseResumeScript

Il ponte inoltra l’azione al gestore delle esecuzioni di questa sessione.

Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PauseResumeScript`.

#### 3. PauseResumeScript

Alterna il flag manuale; non significa sempre riprendere. Pausa manuale e pausa per disconnessione sono indipendenti: la prima non rimuove la seconda. Lo stato 2 non ne indica la causa. Uno script che sospende se stesso non può raggiungere la propria ripresa: usare IDE, gestore o un altro script.

Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `PauseResumeScript`.

#### 4. ToggleManualPause

ToggleManualPause modifica ManualPaused sotto blocco; UpdateGate permette di continuare solo se nessuno dei due tipi di pausa è attivo.

Alterna il flag manuale; non significa sempre riprendere. Pausa manuale e pausa per disconnessione sono indipendenti: la prima non rimuove la seconda. Lo stato 2 non ne indica la causa. Uno script che sospende se stesso non può raggiungere la propria ripresa: usare IDE, gestore o un altro script.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `ToggleManualPause`.

Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.


## Esempi

### Alternare per nome

```vb
# Alternare per nome
#
# Alterna la pausa manuale di un’esecuzione attiva conservandone lo stato.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # MineOre è un nome di esempio. FindNamedRun restituisce il primo indice corrispondente o -1.
    # Chiamare da un altro controller; la seconda chiamata inverte nuovamente la pausa manuale.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- MineOre è un nome di esempio. FindNamedRun restituisce il primo indice corrispondente o -1. Chiamare da un altro controller; la seconda chiamata inverte nuovamente la pausa manuale.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

### Sospendere solo un worker attivo

```vb
# Sospendere solo un worker attivo
#
# Alterna la pausa manuale di un’esecuzione attiva conservandone lo stato.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # La verifica = 1 limita l’azione ai worker in esecuzione. Lo stato 2 non significa riprendere
    # una pausa manuale: può derivare dalla disconnessione.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 1 Then
            UO.PauseResumeScript(index)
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

- La verifica = 1 limita l’azione ai worker in esecuzione. Lo stato 2 non significa riprendere una pausa manuale: può derivare dalla disconnessione.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

### Scegliere per file sorgente

```vb
# Scegliere per file sorgente
#
# Alterna la pausa manuale di un’esecuzione attiva conservandone lo stato.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # Sostituire il percorso assoluto. FindFileRun ignora maiuscole/minuscole e sceglie la prima
    # esecuzione del file, che può contenere più procedure attive.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- Sostituire il percorso assoluto. FindFileRun ignora maiuscole/minuscole e sceglie la prima esecuzione del file, che può contenere più procedure attive.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

---

[ru](API-UO-PauseResumeScript) · [en](API-UO-PauseResumeScript-en) · [uk](API-UO-PauseResumeScript-uk) · [de](API-UO-PauseResumeScript-de) · [fr](API-UO-PauseResumeScript-fr) · [it](API-UO-PauseResumeScript-it) · [es](API-UO-PauseResumeScript-es) · [zh-tw](API-UO-PauseResumeScript-zh-tw) · [ja](API-UO-PauseResumeScript-ja) · [ko](API-UO-PauseResumeScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

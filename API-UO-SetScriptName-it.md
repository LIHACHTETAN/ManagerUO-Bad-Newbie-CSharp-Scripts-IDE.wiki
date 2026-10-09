# UO.SetScriptName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cambia il nome visualizzato di un’esecuzione attiva per distinguerla nell’elenco e tramite GetScriptName.

## Sintassi esatta

```text
UO.SetScriptName(ScriptIndex:Any, Value:Any) -> Unit
```

## Parametri

- `ScriptIndex` — ScriptIndex è obbligatorio: indice corrente ottenuto da GetScriptsList, a partire da 0, poi 1, 2… Non è un serial, un percorso o il risultato di StartScript. Indici negativi o inesistenti non modificano nulla.
- `Value` — Value è obbligatorio ed è convertito in String. Sono ammessi spazi e stringhe vuote. Cambia l’etichetta dell’esecuzione, non il file o la procedura sorgente.

## Restituisce

Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

## Comportamento

- Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.
- Rinomina solo l’esecuzione corrente; un nuovo avvio riprende il nome della procedura. File, sorgente Sub, percorso e chiave restano invariati. Nomi vuoti o duplicati sono ammessi: distinguere tramite percorso. La parola paused nel nome non imposta una pausa.

### Funzioni interne: dalla chiamata al risultato

Sono metodi C# reali. FindNamedRun/FindFileRun sono normali funzioni Basic, definite completamente negli esempi.

#### 1. ExecuteClientApiCompatibility

Il dispatcher converte l’indice in Integer e il nome in String, chiama il ponte e restituisce Unit.

Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SetScriptName

Il ponte inoltra l’azione al gestore delle esecuzioni di questa sessione.

Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetScriptName`.

#### 3. SetScriptName

Rinomina solo l’esecuzione corrente; un nuovo avvio riprende il nome della procedura. File, sorgente Sub, percorso e chiave restano invariati. Nomi vuoti o duplicati sono ammessi: distinguere tramite percorso. La parola paused nel nome non imposta una pausa.

Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `SetScriptName`.

#### 4. MarkRuntimeStateChanged

MarkRuntimeStateChanged aggiorna la revisione dopo la rinomina affinché l’interfaccia aggiorni l’etichetta.

Rinomina solo l’esecuzione corrente; un nuovo avvio riprende il nome della procedura. File, sorgente Sub, percorso e chiave restano invariati. Nomi vuoti o duplicati sono ammessi: distinguere tramite percorso. La parola paused nel nome non imposta una pausa.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `MarkRuntimeStateChanged`.

Agisce solo sulle esecuzioni di questa sessione. Una scheda senza esecuzione non è un’attività attiva. L’arresto non elimina file né disconnette dal server.


## Esempi

### Assegnare un nome alla task

```vb
# Assegnare un nome alla task
#
# Cambia il nome visualizzato di un’esecuzione attiva per distinguerla nell’elenco e tramite
# GetScriptName.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # MineOre viene cercato tra le esecuzioni attive; Mining è il nuovo nome. I nomi di esempio tra
    # virgolette sono sostituibili.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.SetScriptName(index, "Mining")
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

- MineOre viene cercato tra le esecuzioni attive; Mining è il nuovo nome. I nomi di esempio tra virgolette sono sostituibili.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

### Distinguere per file

```vb
# Distinguere per file
#
# Cambia il nome visualizzato di un’esecuzione attiva per distinguerla nell’elenco e tramite
# GetScriptName.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # Sostituire wantedPath con il proprio percorso assoluto. Viene rinominata solo la prima
    # esecuzione; il file resta al suo posto.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.SetScriptName(index, "Worker A")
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

- Sostituire wantedPath con il proprio percorso assoluto. Viene rinominata solo la prima esecuzione; il file resta al suo posto.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

### Inserire lo stato nel nome

```vb
# Inserire lo stato nel nome
#
# Cambia il nome visualizzato di un’esecuzione attiva per distinguerla nell’elenco e tramite
# GetScriptName.
#
# Unit: nessun valore restituito; non confrontare con TRUE/1. Leggere separatamente
# GetScriptState: 0 assente, 1 in esecuzione, 2 in pausa.

SUB Main()
    # Lo stato 2 aggiunge paused al nome. L’etichetta viene aggiornata una sola volta, non segue la
    # ripresa e non controlla la pausa.
    # Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli
    # esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e
    # non conservare un indice attraverso Wait.

    Dim index = FindNamedRun("Mining")
    If index >= 0 Then
        Dim newName = "Mining"
        If UO.GetScriptState(index) = 2 Then
            newName = "Mining (paused)"
        End If
        UO.SetScriptName(index, newName)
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

- Lo stato 2 aggiunge paused al nome. L’etichetta viene aggiornata una sola volta, non segue la ripresa e non controlla la pausa.
- Gli indici cambiano quando terminano altre esecuzioni. Più chiamate non sono atomiche. Gli esempi presuppongono un elenco stabile durante la selezione: cercare di nuovo prima di agire e non conservare un indice attraverso Wait.

---

[ru](API-UO-SetScriptName) · [en](API-UO-SetScriptName-en) · [uk](API-UO-SetScriptName-uk) · [de](API-UO-SetScriptName-de) · [fr](API-UO-SetScriptName-fr) · [it](API-UO-SetScriptName-it) · [es](API-UO-SetScriptName-es) · [zh-tw](API-UO-SetScriptName-zh-tw) · [ja](API-UO-SetScriptName-ja) · [ko](API-UO-SetScriptName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

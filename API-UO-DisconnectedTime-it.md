# UO.DisconnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce la data dell’ultima disconnessione dal gioco. Utile per diagnosi e durata di una connessione conclusa, non per contare i tentativi di accesso.

## Sintassi esatta

```text
UO.DisconnectedTime() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Decimal: giorni dal 1899-12-30 con frazione di giorno. Dopo una perdita: momento in cui il client la rileva; prima della prima perdita: creazione del proprietario della sessione. Non indica stato offline o millisecondi.

## Comportamento

- Nessun argomento. Tutti gli script di una sessione condividono la cronologia: avvio tardivo, pausa e chiusura IDE non la cambiano. Un nuovo processo inizia una nuova cronologia; non è un registro completo.
- Un accesso fallito senza entrare nel mondo non conta come connessione riuscita. I controlli ripetuti offline non cambiano la data di perdita. Per lo stato attuale usare UO.Connected(), non una data diversa da zero.
- Ora locale del computer. La differenza per 86400 dà secondi di calendario; modifiche a orologio o fuso possono alterarla. Per timeout usare Timer() monotono. Chiamate separate non sono uno snapshot atomico; la data non è un ID univoco.
- WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né attivano la riconnessione.

### Funzioni interne: dalla chiamata al risultato

Passaggi C# interni effettivi. Le funzioni utente sono definite completamente negli esempi.

#### 1. EnterWorld

EnterWorld registra l’ingresso; Update rileva la perdita del trasporto; Clear registra l’uscita prima di svuotare il mondo, mantenendo la cronologia.

Nessun argomento. Tutti gli script di una sessione condividono la cronologia: avvio tardivo, pausa e chiusura IDE non la cambiano. Un nuovo processo inizia una nuova cronologia; non è un registro completo.

Sorgente del progetto: `src/ClassicUO.Client/Network/PacketHandlers.cs`; funzione `EnterWorld`.

#### 2. Update

EnterWorld registra l’ingresso; Update rileva la perdita del trasporto; Clear registra l’uscita prima di svuotare il mondo, mantenendo la cronologia.

Nessun argomento. Tutti gli script di una sessione condividono la cronologia: avvio tardivo, pausa e chiusura IDE non la cambiano. Un nuovo processo inizia una nuova cronologia; non è un registro completo.

Sorgente del progetto: `src/ClassicUO.Client/Game/World.cs`; funzione `Update`.

#### 3. Clear

EnterWorld registra l’ingresso; Update rileva la perdita del trasporto; Clear registra l’uscita prima di svuotare il mondo, mantenendo la cronologia.

Un accesso fallito senza entrare nel mondo non conta come connessione riuscita. I controlli ripetuti offline non cambiano la data di perdita. Per lo stato attuale usare UO.Connected(), non una data diversa da zero.

Sorgente del progetto: `src/ClassicUO.Client/Game/World.cs`; funzione `Clear`.

#### 4. Observe

Observe modifica una data solo nei passaggi online/offline. Il costruttore inizializza la data di perdita e lascia vuota quella di ingresso.

Un accesso fallito senza entrare nel mondo non conta come connessione riuscita. I controlli ripetuti offline non cambiano la data di perdita. Per lo stato attuale usare UO.Connected(), non una data diversa da zero.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/SessionConnectionHistory.cs`; funzione `Observe`.

#### 5. GetConnectionTimes

Il bridge legge entrambe le date sul thread di sessione. Runtime sostituisce i vecchi dati dello script ripristinato con la cronologia e converte DateTime con ToOADate.

Nessun argomento. Tutti gli script di una sessione condividono la cronologia: avvio tardivo, pausa e chiusura IDE non la cambiano. Un nuovo processo inizia una nuova cronologia; non è un registro completo.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetConnectionTimes`.

#### 6. UpdateConnectionState

Il bridge legge entrambe le date sul thread di sessione. Runtime sostituisce i vecchi dati dello script ripristinato con la cronologia e converte DateTime con ToOADate.

Decimal: giorni dal 1899-12-30 con frazione di giorno. Dopo una perdita: momento in cui il client la rileva; prima della prima perdita: creazione del proprietario della sessione. Non indica stato offline o millisecondi.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UpdateConnectionState`.

Ora locale del computer. La differenza per 86400 dà secondi di calendario; modifiche a orologio o fuso possono alterarla. Per timeout usare Timer() monotono. Chiamate separate non sono uno snapshot atomico; la data non è un ID univoco.


## Esempi

### Stimare la durata di una connessione conclusa

```vb
# Stimare la durata di una connessione conclusa
#
# Restituisce la data dell’ultima disconnessione dal gioco. Utile per diagnosi e durata di una
# connessione conclusa, non per contare i tentativi di accesso.
#
# Decimal: giorni dal 1899-12-30 con frazione di giorno. Dopo una perdita: momento in cui il
# client la rileva; prima della prima perdita: creazione del proprietario della sessione. Non
# indica stato offline o millisecondi.

SUB Main()
    # CompletedConnectionSeconds() restituisce secondi o -1 se non esiste una connessione conclusa o
    # l’ingresso cambia fra letture. 86400 = secondi al giorno. Usa soltanto l’ultima coppia
    # ingresso/perdita, non la somma storica.
    # WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli
    # esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né
    # attivano la riconnessione.

    Dim seconds = CompletedConnectionSeconds()
    If seconds >= 0 Then
        UO.AddToSystemJournal("Completed connection seconds: " + CStr(seconds))
    End If
END SUB

Function CompletedConnectionSeconds()
    Dim login = UO.ConnectedTime()
    Dim loss = UO.DisconnectedTime()
    If login = 0 OrElse loss < login OrElse UO.Connected() Then
        Return -1
    End If
    If UO.ConnectedTime() <> login Then
        Return -1
    End If
    Return (loss - login) * 86400.0
End Function
```

**Spiegazione dei parametri e dell’esecuzione:**

- CompletedConnectionSeconds() restituisce secondi o -1 se non esiste una connessione conclusa o l’ingresso cambia fra letture. 86400 = secondi al giorno. Usa soltanto l’ultima coppia ingresso/perdita, non la somma storica.
- WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né attivano la riconnessione.

### Richiedere accesso dopo una breve attesa offline

```vb
# Richiedere accesso dopo una breve attesa offline
#
# Restituisce la data dell’ultima disconnessione dal gioco. Utile per diagnosi e durata di una
# connessione conclusa, non per contare i tentativi di accesso.
#
# Decimal: giorni dal 1899-12-30 con frazione di giorno. Dopo una perdita: momento in cui il
# client la rileva; prima della prima perdita: creazione del proprietario della sessione. Non
# indica stato offline o millisecondi.

SUB Main()
    # Il controllore termina se la pausa automatica è attiva; disattivarla prima per eseguire
    # offline. Dopo WAIT(1000), ricontrolla offline e la stessa data di perdita. Connect non
    # garantisce successo e non sostituisce l’impostazione di riconnessione.
    # WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli
    # esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né
    # attivano la riconnessione.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If UO.Connected() Then
        Return
    End If
    Dim loss = UO.DisconnectedTime()
    WAIT(1000)
    If Not UO.Connected() AndAlso UO.DisconnectedTime() = loss Then
        UO.Connect()
    End If
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il controllore termina se la pausa automatica è attiva; disattivarla prima per eseguire offline. Dopo WAIT(1000), ricontrolla offline e la stessa data di perdita. Connect non garantisce successo e non sostituisce l’impostazione di riconnessione.
- WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né attivano la riconnessione.

### Rilevare una perdita fra due controlli

```vb
# Rilevare una perdita fra due controlli
#
# Restituisce la data dell’ultima disconnessione dal gioco. Utile per diagnosi e durata di una
# connessione conclusa, non per contare i tentativi di accesso.
#
# Decimal: giorni dal 1899-12-30 con frazione di giorno. Dopo una perdita: momento in cui il
# client la rileva; prima della prima perdita: creazione del proprietario della sessione. Non
# indica stato offline o millisecondi.

SUB Main()
    # previousLoss rileva una perdita anche dopo la riconnessione. Il budget di 30 secondi richiede
    # che lo script possa eseguire; WAIT(250) libera il thread. Più perdite possono dare una sola
    # notifica.
    # WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli
    # esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né
    # attivano la riconnessione.

    Dim previousLoss = UO.DisconnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.DisconnectedTime() <> previousLoss Then
            UO.AddToSystemJournal("A connection loss occurred; check the session")
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- previousLoss rileva una perdita anche dopo la riconnessione. Il budget di 30 secondi richiede che lo script possa eseguire; WAIT(250) libera il thread. Più perdite possono dare una sola notifica.
- WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né attivano la riconnessione.

---

[ru](API-UO-DisconnectedTime) · [en](API-UO-DisconnectedTime-en) · [uk](API-UO-DisconnectedTime-uk) · [de](API-UO-DisconnectedTime-de) · [fr](API-UO-DisconnectedTime-fr) · [it](API-UO-DisconnectedTime-it) · [es](API-UO-DisconnectedTime-es) · [zh-tw](API-UO-DisconnectedTime-zh-tw) · [ja](API-UO-DisconnectedTime-ja) · [ko](API-UO-DisconnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

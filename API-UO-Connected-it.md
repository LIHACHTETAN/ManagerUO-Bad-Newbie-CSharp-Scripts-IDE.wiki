# UO.Connected

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla se la sessione corrente è entrata nel mondo e la connessione di gioco è aperta. Usare prima di un’azione o durante l’attesa dell’accesso.

## Sintassi esatta

```text
UO.Connected() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer. 1 richiede insieme giocatore, mappa caricata e socket di gioco attivo; altrimenti 0. Finestra aperta, elenco personaggi o TCP durante l’accesso non bastano. Integer Boolean: 1 = TRUE, 0 = FALSE. Confrontabile con numeri o costanti logiche senza virgolette.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Nessun parametro: non passare serial, type, nome o IP. UO.Online(), UO.Connected() e UO.IsOnline() verificano la stessa condizione di questo proprietario di sessione, non di un altro profilo.
- Legge soltanto lo stato locale. Non invia ping, non connette, non riprende script e non controlla Internet. La connessione può cambiare dopo la lettura; 1 non garantisce la prossima azione.
- WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né attivano la riconnessione.

### Funzioni interne: dalla chiamata al risultato

Queste sono le vere fasi interne C#. ReadState è una funzione ausiliaria completamente definita nell’esempio, non un comando integrato nascosto.

#### 1. ExecuteClientApiCompatibility

`UO.Connected()` → `bridge.IsOnline()`.

Nessun parametro: non passare serial, type, nome o IP. UO.Online(), UO.Connected() e UO.IsOnline() verificano la stessa condizione di questo proprietario di sessione, non di un altro profilo.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. IsOnline

IsOnline valuta World.InGame && NetClient.Socket.IsConnected sul thread di sessione. World.InGame richiede Player e Map. Il risultato è 1 o 0.

Invoke legge nel thread del gioco; un thread di lavoro attende l’elaborazione del gestore. L’annullamento dello script interrompe l’attesa. Nessun ritardo o richiesta di rete aggiuntivi.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsOnline`.

Legge soltanto lo stato locale. Non invia ping, non connette, non riprende script e non controlla Internet. La connessione può cambiare dopo la lettura; 1 non garantisce la prossima azione.


## Esempi

### Non usare una competenza offline

```vb
# Non usare una competenza offline
#
# Controlla se la sessione corrente è entrata nel mondo e la connessione di gioco è aperta.
# Usare prima di un’azione o durante l’attesa dell’accesso.
#
# Integer. 1 richiede insieme giocatore, mappa caricata e socket di gioco attivo; altrimenti 0.
# Finestra aperta, elenco personaggi o TCP durante l’accesso non bastano. Integer Boolean: 1 =
# TRUE, 0 = FALSE. Confrontabile con numeri o costanti logiche senza virgolette.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # FALSE equivale a 0. RETURN esce da Main prima di UseSkill. Hiding è il suo unico argomento, il
    # nome della competenza. Con 1 viene solo richiesta; personaggio e server determinano l’esito.
    # Legge soltanto lo stato locale. Non invia ping, non connette, non riprende script e non
    # controlla Internet. La connessione può cambiare dopo la lettura; 1 non garantisce la prossima
    # azione.

    If UO.Connected() = FALSE Then
        Return
    End If
    UO.UseSkill("Hiding")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FALSE equivale a 0. RETURN esce da Main prima di UseSkill. Hiding è il suo unico argomento, il nome della competenza. Con 1 viene solo richiesta; personaggio e server determinano l’esito.
- Legge soltanto lo stato locale. Non invia ping, non connette, non riprende script e non controlla Internet. La connessione può cambiare dopo la lettura; 1 non garantisce la prossima azione.

### Richiedere connessione quando offline

```vb
# Richiedere connessione quando offline
#
# Controlla se la sessione corrente è entrata nel mondo e la connessione di gioco è aperta.
# Usare prima di un’azione o durante l’attesa dell’accesso.
#
# Integer. 1 richiede insieme giocatore, mappa caricata e socket di gioco attivo; altrimenti 0.
# Finestra aperta, elenco personaggi o TCP durante l’accesso non bastano. Integer Boolean: 1 =
# TRUE, 0 = FALSE. Confrontabile con numeri o costanti logiche senza virgolette.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # Il confronto con 0 verifica la connessione, non la riconnessione automatica. Connect senza
    # argomenti usa le impostazioni salvate senza attendere l’ingresso. Richieste ripetute durante
    # l’accesso non devono creare altre sessioni.
    # Legge soltanto lo stato locale. Non invia ping, non connette, non riprende script e non
    # controlla Internet. La connessione può cambiare dopo la lettura; 1 non garantisce la prossima
    # azione.

    If UO.Connected() = 0 Then
        UO.Connect()
    End If
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il confronto con 0 verifica la connessione, non la riconnessione automatica. Connect senza argomenti usa le impostazioni salvate senza attendere l’ingresso. Richieste ripetute durante l’accesso non devono creare altre sessioni.
- Legge soltanto lo stato locale. Non invia ping, non connette, non riprende script e non controlla Internet. La connessione può cambiare dopo la lettura; 1 non garantisce la prossima azione.

### Attendere il mondo con un limite di tempo

```vb
# Attendere il mondo con un limite di tempo
#
# Controlla se la sessione corrente è entrata nel mondo e la connessione di gioco è aperta.
# Usare prima di un’azione o durante l’attesa dell’accesso.
#
# Integer. 1 richiede insieme giocatore, mappa caricata e socket di gioco attivo; altrimenti 0.
# Finestra aperta, elenco personaggi o TCP durante l’accesso non bastano. Integer Boolean: 1 =
# TRUE, 0 = FALSE. Confrontabile con numeri o costanti logiche senza virgolette.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # WaitForWorld(timeoutMs) è una funzione utente interamente definita. 5000 è il budget in ms,
    # WAIT(50) l’intervallo. Valori negativi danno FALSE; 0 accetta solo un mondo già pronto. Timer
    # dà secondi, quindi si moltiplica per 1000. Disattivare prima la pausa automatica, altrimenti
    # Main termina. La funzione non chiama Connect e non annulla un accesso in corso alla scadenza.
    # Legge soltanto lo stato locale. Non invia ping, non connette, non riprende script e non
    # controlla Internet. La connessione può cambiare dopo la lettura; 1 non garantisce la prossima
    # azione.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If WaitForWorld(5000) Then
        UO.UseSkill("Hiding")
    End If
END SUB

Function WaitForWorld(timeoutMs) As Boolean
    If timeoutMs < 0 Then
        Return FALSE
    End If
    Dim started = Timer()
    While Not UO.Connected()
        If (Timer() - started) * 1000.0 >= timeoutMs Then
            Return FALSE
        End If
        WAIT(50)
    Wend
    Return TRUE
End Function
```

**Spiegazione dei parametri e dell’esecuzione:**

- WaitForWorld(timeoutMs) è una funzione utente interamente definita. 5000 è il budget in ms, WAIT(50) l’intervallo. Valori negativi danno FALSE; 0 accetta solo un mondo già pronto. Timer dà secondi, quindi si moltiplica per 1000. Disattivare prima la pausa automatica, altrimenti Main termina. La funzione non chiama Connect e non annulla un accesso in corso alla scadenza.
- Legge soltanto lo stato locale. Non invia ping, non connette, non riprende script e non controlla Internet. La connessione può cambiare dopo la lettura; 1 non garantisce la prossima azione.

---

[ru](API-UO-Connected) · [en](API-UO-Connected-en) · [uk](API-UO-Connected-uk) · [de](API-UO-Connected-de) · [fr](API-UO-Connected-fr) · [it](API-UO-Connected-it) · [es](API-UO-Connected-es) · [zh-tw](API-UO-Connected-zh-tw) · [ja](API-UO-Connected-ja) · [ko](API-UO-Connected-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

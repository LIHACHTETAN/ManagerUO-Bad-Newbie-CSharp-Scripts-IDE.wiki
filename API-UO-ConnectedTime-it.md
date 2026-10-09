# UO.ConnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce la data dell’ultimo ingresso riuscito nel mondo. Consente di rilevare una nuova connessione dopo un’attesa o pausa prima di continuare il lavoro.

## Sintassi esatta

```text
UO.ConnectedTime() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Decimal: giorni dal 1899-12-30; parte frazionaria = ora del giorno (OLE Automation date). 0 indica che questo processo di sessione non è mai entrato nel mondo. Dopo la disconnessione conserva l’ultimo ingresso. Non Boolean né durata in secondi.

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

Decimal: giorni dal 1899-12-30; parte frazionaria = ora del giorno (OLE Automation date). 0 indica che questo processo di sessione non è mai entrato nel mondo. Dopo la disconnessione conserva l’ultimo ingresso. Non Boolean né durata in secondi.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UpdateConnectionState`.

Ora locale del computer. La differenza per 86400 dà secondi di calendario; modifiche a orologio o fuso possono alterarla. Per timeout usare Timer() monotono. Chiamate separate non sono uno snapshot atomico; la data non è un ID univoco.


## Esempi

### Richiedere il primo accesso

```vb
# Richiedere il primo accesso
#
# Restituisce la data dell’ultimo ingresso riuscito nel mondo. Consente di rilevare una nuova
# connessione dopo un’attesa o pausa prima di continuare il lavoro.
#
# Decimal: giorni dal 1899-12-30; parte frazionaria = ora del giorno (OLE Automation date). 0
# indica che questo processo di sessione non è mai entrato nel mondo. Dopo la disconnessione
# conserva l’ultimo ingresso. Non Boolean né durata in secondi.

SUB Main()
    # 0 verifica l’assenza di accessi in questo processo. Connect richiede solo l’accesso con il
    # profilo salvato. L’esempio non ripristina una connessione già conclusa.
    # WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli
    # esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né
    # attivano la riconnessione.

    If UO.ConnectedTime() = 0 Then
        UO.Connect()
    End If
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 verifica l’assenza di accessi in questo processo. Connect richiede solo l’accesso con il profilo salvato. L’esempio non ripristina una connessione già conclusa.
- WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né attivano la riconnessione.

### Annullare un bersaglio in attesa dopo un nuovo accesso

```vb
# Annullare un bersaglio in attesa dopo un nuovo accesso
#
# Restituisce la data dell’ultimo ingresso riuscito nel mondo. Consente di rilevare una nuova
# connessione dopo un’attesa o pausa prima di continuare il lavoro.
#
# Decimal: giorni dal 1899-12-30; parte frazionaria = ora del giorno (OLE Automation date). 0
# indica che questo processo di sessione non è mai entrato nel mondo. Dopo la disconnessione
# conserva l’ultimo ingresso. Non Boolean né durata in secondi.

SUB Main()
    # 30.0 è il budget Timer in secondi; 250 l’intervallo WAIT in ms. Una nuova data d’ingresso
    # provoca CancelWaitTarget per eliminare il vecchio bersaglio in attesa. Senza nuovo ingresso il
    # ciclo termina senza agire.
    # WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli
    # esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né
    # attivano la riconnessione.

    Dim login = UO.ConnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.Connected() AndAlso UO.ConnectedTime() <> login Then
            UO.CancelWaitTarget()
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 30.0 è il budget Timer in secondi; 250 l’intervallo WAIT in ms. Una nuova data d’ingresso provoca CancelWaitTarget per eliminare il vecchio bersaglio in attesa. Senza nuovo ingresso il ciclo termina senza agire.
- WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né attivano la riconnessione.

### Controllare la connessione prima di continuare

```vb
# Controllare la connessione prima di continuare
#
# Restituisce la data dell’ultimo ingresso riuscito nel mondo. Consente di rilevare una nuova
# connessione dopo un’attesa o pausa prima di continuare il lavoro.
#
# Decimal: giorni dal 1899-12-30; parte frazionaria = ora del giorno (OLE Automation date). 0
# indica che questo processo di sessione non è mai entrato nel mondo. Dopo la disconnessione
# conserva l’ultimo ingresso. Non Boolean né durata in secondi.

SUB Main()
    # SameConnection(login) restituisce Boolean. Salva la data, attende 500 ms e impedisce di
    # continuare offline o dopo un nuovo ingresso. Il ricontrollo non garantisce la disponibilità
    # futura.
    # WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli
    # esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né
    # attivano la riconnessione.

    Dim login = UO.ConnectedTime()
    WAIT(500)
    If Not SameConnection(login) Then
        Return
    End If
    UO.AddToSystemJournal("Same connection; continue this batch")
END SUB

Function SameConnection(login) As Boolean
    Return login <> 0 AndAlso UO.Connected() AndAlso UO.ConnectedTime() = login
End Function
```

**Spiegazione dei parametri e dell’esecuzione:**

- SameConnection(login) restituisce Boolean. Salva la data, attende 500 ms e impedisce di continuare offline o dopo un nuovo ingresso. Il ricontrollo non garantisce la disponibilità futura.
- WAIT riceve millisecondi. Pausa automatica alla disconnessione e pausa manuale ritardano gli esempi: i timeout sono verificati alla ripresa. Queste letture non riprendono script né attivano la riconnessione.

---

[ru](API-UO-ConnectedTime) · [en](API-UO-ConnectedTime-en) · [uk](API-UO-ConnectedTime-uk) · [de](API-UO-ConnectedTime-de) · [fr](API-UO-ConnectedTime-fr) · [it](API-UO-ConnectedTime-it) · [es](API-UO-ConnectedTime-es) · [zh-tw](API-UO-ConnectedTime-zh-tw) · [ja](API-UO-ConnectedTime-ja) · [ko](API-UO-ConnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

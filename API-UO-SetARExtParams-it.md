# UO.SetARExtParams

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Sceglie un server dall’elenco e un personaggio per un accesso successivo con lo stesso account.

## Sintassi esatta

```text
UO.SetARExtParams() -> Unit
UO.SetARExtParams(ShardName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any, UseAtEveryConnect:Any) -> Unit
```

## Parametri

- `ShardName` — Nome visualizzato facoltativo del server, non IP o porta. Vuoto o omesso usa ShardName corrente; gli spazi esterni vengono rimossi.
- `CharName` — Nome facoltativo di un personaggio esistente. Vuoto o omesso usa il nome di self se noto. Non è slot o serial; un nome ha priorità sullo slot del profilo.
- `UseAtEveryConnect` — Flag facoltativo: FALSE/0 predefinito per un accesso riuscito; TRUE/1 o altro intero non nullo conserva la scelta per gli accessi successivi della sessione.

## Restituisce

Unit: nessun valore. Configura un accesso futuro senza confermare connessione o esistenza del personaggio.

## Comportamento

- Nel gestore una scelta singola sopravvive ai tentativi di rete falliti e viene consumata solo entrando nel mondo. Poi tornano le impostazioni del profilo. La scelta persistente dura fino alla modifica o chiusura del proprietario della sessione; il file profilo non cambia. Una nuova scelta durante l’accesso resta disponibile per quello successivo.
- Nel client grafico autonomo il server viene salvato come LastServerName e il personaggio passa da LastCharacterManager. Un accesso riuscito memorizza anche l’ultimo personaggio: la scelta singola non ripristina automaticamente quello precedente. L’override persistente dura nel processo.
- Non abilita la riconnessione né disconnette. SetARStatus, Connect e Disconnect sono separati. I nomi devono esistere negli elenchi, senza distinzione maiuscole/minuscole. Senza ingresso automatico nel gestore resta la scelta manuale. Offline self può essere ignoto: indicare i nomi. Account, password, IP, porta ed Encryption restano invariati; valori vuoti senza nome corrente noto non cancellano scelte precedenti.

### Funzioni interne: dalla chiamata al risultato

Sceglie un server dall’elenco e un personaggio per un accesso successivo con lo stesso account.

#### 1. ExecuteClientApiCompatibility

Nome visualizzato facoltativo del server, non IP o porta. Vuoto o omesso usa ShardName corrente; gli spazi esterni vengono rimossi. Nome facoltativo di un personaggio esistente. Vuoto o omesso usa il nome di self se noto. Non è slot o serial; un nome ha priorità sullo slot del profilo. Flag facoltativo: FALSE/0 predefinito per un accesso riuscito; TRUE/1 o altro intero non nullo conserva la scelta per gli accessi successivi della sessione.

Unit: nessun valore. Configura un accesso futuro senza confermare connessione o esistenza del personaggio.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SetReconnectSelection

Nel gestore una scelta singola sopravvive ai tentativi di rete falliti e viene consumata solo entrando nel mondo. Poi tornano le impostazioni del profilo. La scelta persistente dura fino alla modifica o chiusura del proprietario della sessione; il file profilo non cambia. Una nuova scelta durante l’accesso resta disponibile per quello successivo. Nel client grafico autonomo il server viene salvato come LastServerName e il personaggio passa da LastCharacterManager. Un accesso riuscito memorizza anche l’ultimo personaggio: la scelta singola non ripristina automaticamente quello precedente. L’override persistente dura nel processo.

Non abilita la riconnessione né disconnette. SetARStatus, Connect e Disconnect sono separati. I nomi devono esistere negli elenchi, senza distinzione maiuscole/minuscole. Senza ingresso automatico nel gestore resta la scelta manuale. Offline self può essere ignoto: indicare i nomi. Account, password, IP, porta ed Encryption restano invariati; valori vuoti senza nome corrente noto non cancellano scelte precedenti.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetReconnectSelection`.

#### 3. BeginAttempt

Nel gestore una scelta singola sopravvive ai tentativi di rete falliti e viene consumata solo entrando nel mondo. Poi tornano le impostazioni del profilo. La scelta persistente dura fino alla modifica o chiusura del proprietario della sessione; il file profilo non cambia. Una nuova scelta durante l’accesso resta disponibile per quello successivo.

Nome facoltativo di un personaggio esistente. Vuoto o omesso usa il nome di self se noto. Non è slot o serial; un nome ha priorità sullo slot del profilo.

Sorgente del progetto: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; funzione `BeginAttempt`.

#### 4. CompleteLogin

Nel gestore una scelta singola sopravvive ai tentativi di rete falliti e viene consumata solo entrando nel mondo. Poi tornano le impostazioni del profilo. La scelta persistente dura fino alla modifica o chiusura del proprietario della sessione; il file profilo non cambia. Una nuova scelta durante l’accesso resta disponibile per quello successivo.

Unit: nessun valore. Configura un accesso futuro senza confermare connessione o esistenza del personaggio.

Sorgente del progetto: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; funzione `CompleteLogin`.

Non abilita la riconnessione né disconnette. SetARStatus, Connect e Disconnect sono separati. I nomi devono esistere negli elenchi, senza distinzione maiuscole/minuscole. Senza ingresso automatico nel gestore resta la scelta manuale. Offline self può essere ignoto: indicare i nomi. Account, password, IP, porta ed Encryption restano invariati; valori vuoti senza nome corrente noto non cancellano scelte precedenti.


## Esempi

### SetARExtParams — 1

```vb
# SetARExtParams — 1
#
# Sceglie un server dall’elenco e un personaggio per un accesso successivo con lo stesso
# account.
#
# Unit: nessun valore. Configura un accesso futuro senza confermare connessione o esistenza del
# personaggio.

SUB Main()
    # Esempio 1 solo online: stringhe vuote per i nomi correnti, TRUE per conservarli,
    # SetARStatus(TRUE) per abilitare la riconnessione senza riconnettersi subito.

    If Not UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("", "", TRUE)
    UO.SetARStatus(TRUE)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Esempio 1 solo online: stringhe vuote per i nomi correnti, TRUE per conservarli, SetARStatus(TRUE) per abilitare la riconnessione senza riconnettersi subito.

### SetARExtParams — 2

```vb
# SetARExtParams — 2
#
# Sceglie un server dall’elenco e un personaggio per un accesso successivo con lo stesso
# account.
#
# Unit: nessun valore. Configura un accesso futuro senza confermare connessione o esistenza del
# personaggio.

SUB Main()
    # Esempio 2 cerca Example Character in GetCharsListForShard. Indici da 0; LCase ignora le
    # maiuscole. FALSE indica un accesso riuscito; seguono abilitazione della riconnessione e
    # Disconnect. Sostituire il nome. Se manca, la connessione resta. La pausa automatica può
    # ritardare RETURN fino al rientro.

    If Not UO.Connected() Then
        Return
    End If
    Dim wanted = "Example Character"
    Dim names = UO.GetCharsListForShard()
    Dim i = 0
    While i < GetArrayLength(names)
        If LCase(names[i]) = LCase(wanted) Then
            UO.SetARExtParams("", names[i], FALSE)
            UO.SetARStatus(TRUE)
            UO.Disconnect()
            Return
        End If
        i += 1
    Wend
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Esempio 2 cerca Example Character in GetCharsListForShard. Indici da 0; LCase ignora le maiuscole. FALSE indica un accesso riuscito; seguono abilitazione della riconnessione e Disconnect. Sostituire il nome. Se manca, la connessione resta. La pausa automatica può ritardare RETURN fino al rientro.

### SetARExtParams — 3

```vb
# SetARExtParams — 3
#
# Sceglie un server dall’elenco e un personaggio per un accesso successivo con lo stesso
# account.
#
# Unit: nessun valore. Configura un accesso futuro senza confermare connessione o esistenza del
# personaggio.

SUB Main()
    # Esempio 3 per uno script offline in esecuzione. Sostituire Example Shard e Example Character.
    # TRUE conserva la scelta, SetARStatus(FALSE) disabilita i tentativi automatici, Connect
    # richiede un accesso con credenziali salvate senza attendere il mondo. Uno script in pausa
    # automatica va prima ripreso.

    If UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("Example Shard", "Example Character", TRUE)
    UO.SetARStatus(FALSE)
    UO.Connect()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Esempio 3 per uno script offline in esecuzione. Sostituire Example Shard e Example Character. TRUE conserva la scelta, SetARStatus(FALSE) disabilita i tentativi automatici, Connect richiede un accesso con credenziali salvate senza attendere il mondo. Uno script in pausa automatica va prima ripreso.

---

[ru](API-UO-SetARExtParams) · [en](API-UO-SetARExtParams-en) · [uk](API-UO-SetARExtParams-uk) · [de](API-UO-SetARExtParams-de) · [fr](API-UO-SetARExtParams-fr) · [it](API-UO-SetARExtParams-it) · [es](API-UO-SetARExtParams-es) · [zh-tw](API-UO-SetARExtParams-zh-tw) · [ja](API-UO-SetARExtParams-ja) · [ko](API-UO-SetARExtParams-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

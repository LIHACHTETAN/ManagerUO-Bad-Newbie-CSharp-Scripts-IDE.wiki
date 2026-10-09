# UO.CheckLag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Verifica una nuova risposta del server entro il tempo stabilito, ad esempio prima di continuare dopo un ritardo di rete.

## Sintassi esatta

```text
UO.CheckLag() -> Integer
UO.CheckLag(timeout:Any, retries:Any) -> Integer
UO.CheckLag(timeoutMS:Any) -> Any
```

## Parametri

- `timeout` — timeout / timeoutMS: attesa per tentativo in millisecondi, convertita in Integer con minimo 0. Con 0 può partire una richiesta ma senza attesa; non è un timeout infinito.
- `timeoutMS` — timeout / timeoutMS: attesa per tentativo in millisecondi, convertita in Integer con minimo 0. Con 0 può partire una richiesta ma senza attesa; non è un timeout infinito.
- `retries` — retries è il TOTALE dei tentativi, non le ripetizioni aggiuntive. Integer con minimo 1. (250, 3): al massimo tre tentativi da 250 ms, fino al primo successo.

## Restituisce

Integer Boolean: 1 = TRUE per una nuova risposta; 0 = FALSE se richiesta impossibile o timeout. Anche la forma Any a un parametro restituisce questo Integer, non latenza o numero di tentativi.

## Comportamento

- CheckLag(): un tentativo fino a 10000 ms. CheckLag(timeoutMS): un tentativo con quell’attesa. CheckLag(timeout, retries): fino al successo o all’esaurimento del totale.
- L’attesa ritarda lo script chiamante, senza confermare azioni di gioco. Nessuna riconnessione o modifica della rete. Il server può ignorare echo: un fallimento non prova la disconnessione. La pianificazione influenza la durata. Non sondare ogni fotogramma; fermare lo script interrompe l’attesa.
- [UO.GetPing](API-UO-GetPing-it) · [UO.CheckLag](API-UO-CheckLag-it) · [UO.IsOnline](API-UO-IsOnline-it)

### Funzioni interne: dalla chiamata al risultato

Verifica una nuova risposta del server entro il tempo stabilito, ad esempio prima di continuare dopo un ritardo di rete.

#### 1. CheckLag

timeout, retries

CheckLag(): un tentativo fino a 10000 ms. CheckLag(timeoutMS): un tentativo con quell’attesa. CheckLag(timeout, retries): fino al successo o all’esaurimento del totale.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CheckLag`.

#### 2. TryProbeServerPing

timeoutMs

TryProbeServerPing controlla mondo e connessione nel thread di gioco, invia un token con SendPingProbe e attende un nuovo echo tramite Wait di massimo 10 ms. PingReceived aggiorna ServerPing. Un timeout non riusa una vecchia misura riuscita.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TryProbeServerPing`.

#### 3. PingReceived

idx

TryProbeServerPing controlla mondo e connessione nel thread di gioco, invia un token con SendPingProbe e attende un nuovo echo tramite Wait di massimo 10 ms. PingReceived aggiorna ServerPing. Un timeout non riusa una vecchia misura riuscita.

Sorgente del progetto: `src/ClassicUO.Client/Network/NetStatistics.cs`; funzione `PingReceived`.

L’attesa ritarda lo script chiamante, senza confermare azioni di gioco. Nessuna riconnessione o modifica della rete. Il server può ignorare echo: un fallimento non prova la disconnessione. La pianificazione influenza la durata. Non sondare ogni fotogramma; fermare lo script interrompe l’attesa.


## Esempi

### CheckLag — 1

```vb
# CheckLag — 1
#
# Verifica una nuova risposta del server entro il tempo stabilito, ad esempio prima di
# continuare dopo un ritardo di rete.
#
# Integer Boolean: 1 = TRUE per una nuova risposta; 0 = FALSE se richiesta impossibile o
# timeout. Anche la forma Any a un parametro restituisce questo Integer, non latenza o numero di
# tentativi.

SUB Main()
    # Senza parametri l’attesa può durare dieci secondi. TRUE significa nuovo echo. Hiding è
    # richiesto separatamente e può essere rifiutato dal gioco.

    IF UO.CheckLag() = TRUE THEN
        UO.UseSkill("Hiding")
    ELSE
        UO.Print("No fresh server response")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Senza parametri l’attesa può durare dieci secondi. TRUE significa nuovo echo. Hiding è richiesto separatamente e può essere rifiutato dal gioco.

### CheckLag — 2

```vb
# CheckLag — 2
#
# Verifica una nuova risposta del server entro il tempo stabilito, ad esempio prima di
# continuare dopo un ritardo di rete.
#
# Integer Boolean: 1 = TRUE per una nuova risposta; 0 = FALSE se richiesta impossibile o
# timeout. Anche la forma Any a un parametro restituisce questo Integer, non latenza o numero di
# tentativi.

SUB Main()
    # 250 è l’attesa per tentativo e 3 il totale. Il successo ferma i tentativi; 0 impedisce
    # l’azione successiva. Non è una misura di 250 ms né tre tentativi aggiuntivi.

    VAR responsive = UO.CheckLag(250, 3)
    IF responsive = 0 THEN
        UO.Print("No response after the allowed attempts")
        RETURN
    END IF
    UO.Print("Fresh response received; the script can continue")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 250 è l’attesa per tentativo e 3 il totale. Il successo ferma i tentativi; 0 impedisce l’azione successiva. Non è una misura di 250 ms né tre tentativi aggiuntivi.

### CheckLag — 3

```vb
# CheckLag — 3
#
# Verifica una nuova risposta del server entro il tempo stabilito, ad esempio prima di
# continuare dopo un ritardo di rete.
#
# Integer Boolean: 1 = TRUE per una nuova risposta; 0 = FALSE se richiesta impossibile o
# timeout. Anche la forma Any a un parametro restituisce questo Integer, non latenza o numero di
# tentativi.

SUB Main()
    # CanContinue(timeoutMs, attempts) controlla UO.IsOnline e una nuova risposta. Qui FALSE = 0.
    # 500 ms e due tentativi sono parametri distinti; nessuna riconnessione automatica.

    IF NOT CanContinue(500, 2) THEN
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB

FUNCTION CanContinue(timeoutMs, attempts)
    IF UO.IsOnline() = FALSE THEN
        RETURN FALSE
    END IF
    RETURN UO.CheckLag(timeoutMs, attempts) = TRUE
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- CanContinue(timeoutMs, attempts) controlla UO.IsOnline e una nuova risposta. Qui FALSE = 0. 500 ms e due tentativi sono parametri distinti; nessuna riconnessione automatica.

---

[ru](API-UO-CheckLag) · [en](API-UO-CheckLag-en) · [uk](API-UO-CheckLag-uk) · [de](API-UO-CheckLag-de) · [fr](API-UO-CheckLag-fr) · [it](API-UO-CheckLag-it) · [es](API-UO-CheckLag-es) · [zh-tw](API-UO-CheckLag-zh-tw) · [ja](API-UO-CheckLag-ja) · [ko](API-UO-CheckLag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

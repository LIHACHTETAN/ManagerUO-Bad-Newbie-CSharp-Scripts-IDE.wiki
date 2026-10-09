# UO.GetPing

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la latenza del server di gioco: senza argomento l’ultima misura, con timeout una nuova risposta.

## Sintassi esatta

```text
UO.GetPing() -> Integer
UO.GetPing(timeout:Any) -> Integer
```

## Parametri

- `timeout` — timeout / timeoutMS: attesa per tentativo in millisecondi, convertita in Integer con minimo 0. Con 0 può partire una richiesta ma senza attesa; non è un timeout infinito.

## Restituisce

Integer in millisecondi: >= 0 è una misura, anche 0 ms. -1 significa non disponibile; nella forma con timeout, richiesta impossibile o risposta tardiva. Non è Boolean: 0 non è errore, -1 non è successo.

## Comportamento

- GetPing() non invia nulla e legge subito l’ultimo ServerPing. Una vecchia misura non prova che la connessione sia sana ora. È l’echo del server, non l’indicatore mediato/TCP alternativo né ICMP Ping(host). GetPing(timeout) attende una nuova risposta e legge l’ultima misura del server.
- L’attesa ritarda lo script chiamante, senza confermare azioni di gioco. Nessuna riconnessione o modifica della rete. Il server può ignorare echo: un fallimento non prova la disconnessione. La pianificazione influenza la durata. Non sondare ogni fotogramma; fermare lo script interrompe l’attesa.
- [UO.GetPing](API-UO-GetPing-it) · [UO.CheckLag](API-UO-CheckLag-it) · [UO.IsOnline](API-UO-IsOnline-it)

### Funzioni interne: dalla chiamata al risultato

Legge la latenza del server di gioco: senza argomento l’ultima misura, con timeout una nuova risposta.

#### 1. GetPing

timeout

GetPing() non invia nulla e legge subito l’ultimo ServerPing. Una vecchia misura non prova che la connessione sia sana ora. È l’echo del server, non l’indicatore mediato/TCP alternativo né ICMP Ping(host). GetPing(timeout) attende una nuova risposta e legge l’ultima misura del server.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetPing`.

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

### GetPing — 1

```vb
# GetPing — 1
#
# Legge la latenza del server di gioco: senza argomento l’ultima misura, con timeout una nuova
# risposta.
#
# Integer in millisecondi: >= 0 è una misura, anche 0 ms. -1 significa non disponibile; nella
# forma con timeout, richiesta impossibile o risposta tardiva. Non è Boolean: 0 non è errore, -1
# non è successo.

SUB Main()
    # Cache senza nuovo traffico: soglia 250 ms, attesa dello script di 50 o 200 ms. Valori
    # sconosciuti gestiti separatamente. Sono esempi, non limiti universali del server.

    VAR pingMs = UO.GetPing()
    IF pingMs < 0 THEN
        UO.Print("No server latency sample")
        RETURN
    END IF
    VAR delayMs = 50
    IF pingMs > 250 THEN
        delayMs = 200
    END IF
    WAIT(delayMs)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cache senza nuovo traffico: soglia 250 ms, attesa dello script di 50 o 200 ms. Valori sconosciuti gestiti separatamente. Sono esempi, non limiti universali del server.

### GetPing — 2

```vb
# GetPing — 2
#
# Legge la latenza del server di gioco: senza argomento l’ultima misura, con timeout una nuova
# risposta.
#
# Integer in millisecondi: >= 0 è una misura, anche 0 ms. -1 significa non disponibile; nella
# forma con timeout, richiesta impossibile o risposta tardiva. Non è Boolean: 0 non è errore, -1
# non è successo.

SUB Main()
    # 1000 è il timeout in millisecondi. -1 termina la procedura. Una misura valida permette una
    # richiesta Hiding separata, ma non ne prova il successo.

    VAR pingMs = UO.GetPing(1000)
    IF pingMs = -1 THEN
        UO.Print("No fresh server response")
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1000 è il timeout in millisecondi. -1 termina la procedura. Una misura valida permette una richiesta Hiding separata, ma non ne prova il successo.

### GetPing — 3

```vb
# GetPing — 3
#
# Legge la latenza del server di gioco: senza argomento l’ultima misura, con timeout una nuova
# risposta.
#
# Integer in millisecondi: >= 0 è una misura, anche 0 ms. -1 significa non disponibile; nella
# forma con timeout, richiesta impossibile o risposta tardiva. Non è Boolean: 0 non è errore, -1
# non è successo.

SUB Main()
    # MeanPing(samples, timeoutMs) completa: tre tentativi da 500 ms; fallimenti esclusi dalla
    # media, -1 senza successi. samples: 1–10; WAIT(100) distanzia le richieste.

    VAR meanMs = MeanPing(3, 500)
    IF meanMs < 0 THEN
        UO.Print("No successful samples")
    ELSE
        UO.Print("Measured mean, ms: " + CStr(meanMs))
    END IF
END SUB

FUNCTION MeanPing(samples, timeoutMs)
    IF samples < 1 OR samples > 10 THEN
        RETURN -1
    END IF
    VAR total = 0
    VAR count = 0
    FOR VAR i = 1 TO samples
        VAR current = UO.GetPing(timeoutMs)
        IF current >= 0 THEN
            total = total + current
            count = count + 1
        END IF
        WAIT(100)
    NEXT
    IF count = 0 THEN
        RETURN -1
    END IF
    RETURN total / count
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- MeanPing(samples, timeoutMs) completa: tre tentativi da 500 ms; fallimenti esclusi dalla media, -1 senza successi. samples: 1–10; WAIT(100) distanzia le richieste.

---

[ru](API-UO-GetPing) · [en](API-UO-GetPing-en) · [uk](API-UO-GetPing-uk) · [de](API-UO-GetPing-de) · [fr](API-UO-GetPing-fr) · [it](API-UO-GetPing-it) · [es](API-UO-GetPing-es) · [zh-tw](API-UO-GetPing-zh-tw) · [ja](API-UO-GetPing-ja) · [ko](API-UO-GetPing-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

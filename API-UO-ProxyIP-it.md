# UO.ProxyIP

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Proxy](UO-Topic-proxy)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l’host proxy del profilo corrente per verificare il percorso prima di connettersi.

## Sintassi esatta

```text
UO.ProxyIP() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

String: IP o nome DNS configurato del proxy; vuoto per connessione diretta. Non risolve il DNS e non è l’indirizzo del server di gioco.

## Comportamento

- Nessun argomento. Legge la configurazione della sessione anche offline. Non attiva, disattiva o contatta il proxy, non riconnette e non rivela credenziali. Full autonomo senza proxy gestito restituisce i valori diretti. Modificare il profilo e riavviare la sua sessione per applicare cambiamenti; login e gioco usano lo stesso profilo.

### Funzioni interne: dalla chiamata al risultato

Nessun argomento. Legge la configurazione della sessione anche offline. Non attiva, disattiva o contatta il proxy, non riconnette e non rivela credenziali. Full autonomo senza proxy gestito restituisce i valori diretti. Modificare il profilo e riavviare la sua sessione per applicare cambiamenti; login e gioco usano lo stesso profilo.

#### 1. ExecuteLegacyManualAlias

Legge l’host proxy del profilo corrente per verificare il percorso prima di connettersi.

String: IP o nome DNS configurato del proxy; vuoto per connessione diretta. Non risolve il DNS e non è l’indirizzo del server di gioco.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. ProxyAddress

Nessun argomento. Legge la configurazione della sessione anche offline. Non attiva, disattiva o contatta il proxy, non riconnette e non rivela credenziali. Full autonomo senza proxy gestito restituisce i valori diretti. Modificare il profilo e riavviare la sua sessione per applicare cambiamenti; login e gioco usano lo stesso profilo.

String: IP o nome DNS configurato del proxy; vuoto per connessione diretta. Non risolve il DNS e non è l’indirizzo del server di gioco.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ProxyAddress`.




## Esempi

### UO.ProxyIP — 1

```vb
# UO.ProxyIP — 1
#
# Legge l’host proxy del profilo corrente per verificare il percorso prima di connettersi.
#
# String: IP o nome DNS configurato del proxy; vuoto per connessione diretta. Non risolve il DNS
# e non è l’indirizzo del server di gioco.

SUB Main()
    # Main restituisce l’impostazione corrente. Per proxy.example.invalid:1080:
    # "proxy.example.invalid", 1080, UseProxy = 1. In diretto: "", 0, 0. Il dominio è un segnaposto,
    # non un proxy disponibile.

    RETURN UO.ProxyIP()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Main restituisce l’impostazione corrente. Per proxy.example.invalid:1080: "proxy.example.invalid", 1080, UseProxy = 1. In diretto: "", 0, 0. Il dominio è un segnaposto, non un proxy disponibile.

### UO.ProxyIP — 2

```vb
# UO.ProxyIP — 2
#
# Legge l’host proxy del profilo corrente per verificare il percorso prima di connettersi.
#
# String: IP o nome DNS configurato del proxy; vuoto per connessione diretta. Non risolve il DNS
# e non è l’indirizzo del server di gioco.

SUB Main()
    # La lista contiene due nomi esatti consentiti. Solo con UseProxy attivo il ciclo controlla il
    # nome; restituisce 1 se corrisponde, altrimenti 0. Sostituire i nomi; non verifica l’identità
    # del proxy remoto.

    DIM allowed[1]
    allowed[0] = "proxy.example.invalid"
    allowed[1] = "127.0.0.1"
    IF UO.UseProxy() THEN
        VAR index = 0
        WHILE index < GetArrayLength(allowed)
            IF UO.ProxyIP() = allowed[index] THEN
                RETURN 1
            END IF
            index = index + 1
        WEND
    END IF
    RETURN 0
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La lista contiene due nomi esatti consentiti. Solo con UseProxy attivo il ciclo controlla il nome; restituisce 1 se corrisponde, altrimenti 0. Sostituire i nomi; non verifica l’identità del proxy remoto.

### UO.ProxyIP — 3

```vb
# UO.ProxyIP — 3
#
# Legge l’host proxy del profilo corrente per verificare il percorso prima di connettersi.
#
# String: IP o nome DNS configurato del proxy; vuoto per connessione diretta. Non risolve il DNS
# e non è l’indirizzo del server di gioco.

SUB Main()
    # RequireRoute riceve address="proxy.example.invalid", port=1080 e controlla le tre impostazioni
    # prima di UO.Connect. Se diverse, restituisce 0 senza connessione. Se corrispondono, richiede
    # la connessione e restituisce 1, senza garantirne il successo. Sostituire i segnaposto e
    # controllare UO.Connected separatamente.

    RETURN RequireRoute("proxy.example.invalid",1080)
END SUB

SUB RequireRoute(address,port)
    IF NOT UO.UseProxy() THEN
        RETURN 0
    END IF
    IF UO.ProxyIP() <> address OR UO.ProxyPort() <> port THEN
        RETURN 0
    END IF
    UO.Connect()
    RETURN 1
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- RequireRoute riceve address="proxy.example.invalid", port=1080 e controlla le tre impostazioni prima di UO.Connect. Se diverse, restituisce 0 senza connessione. Se corrispondono, richiede la connessione e restituisce 1, senza garantirne il successo. Sostituire i segnaposto e controllare UO.Connected separatamente.

[Русский](API-UO-ProxyIP) · [English](API-UO-ProxyIP-en) · [Українська](API-UO-ProxyIP-uk) · [Français](API-UO-ProxyIP-fr) · [Deutsch](API-UO-ProxyIP-de) · [Italiano](API-UO-ProxyIP-it) · [Español](API-UO-ProxyIP-es) · [繁體中文](API-UO-ProxyIP-zh-tw) · [日本語](API-UO-ProxyIP-ja) · [한국어](API-UO-ProxyIP-ko)

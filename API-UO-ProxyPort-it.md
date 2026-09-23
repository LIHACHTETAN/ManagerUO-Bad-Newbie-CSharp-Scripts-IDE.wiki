# UO.ProxyPort

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Proxy](UO-Topic-proxy)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la porta proxy del profilo corrente per verificare host e porta.

## Sintassi esatta

```text
UO.ProxyPort() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer: porta proxy configurata in 1..65535, oppure 0 in connessione diretta. Non è la porta del server di gioco.

## Comportamento

- Nessun argomento. Legge la configurazione della sessione anche offline. Non attiva, disattiva o contatta il proxy, non riconnette e non rivela credenziali. Full autonomo senza proxy gestito restituisce i valori diretti. Modificare il profilo e riavviare la sua sessione per applicare cambiamenti; login e gioco usano lo stesso profilo.

### Funzioni interne: dalla chiamata al risultato

Nessun argomento. Legge la configurazione della sessione anche offline. Non attiva, disattiva o contatta il proxy, non riconnette e non rivela credenziali. Full autonomo senza proxy gestito restituisce i valori diretti. Modificare il profilo e riavviare la sua sessione per applicare cambiamenti; login e gioco usano lo stesso profilo.

#### 1. ExecuteLegacyManualAlias

Legge la porta proxy del profilo corrente per verificare host e porta.

Integer: porta proxy configurata in 1..65535, oppure 0 in connessione diretta. Non è la porta del server di gioco.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. ProxyPort

Nessun argomento. Legge la configurazione della sessione anche offline. Non attiva, disattiva o contatta il proxy, non riconnette e non rivela credenziali. Full autonomo senza proxy gestito restituisce i valori diretti. Modificare il profilo e riavviare la sua sessione per applicare cambiamenti; login e gioco usano lo stesso profilo.

Integer: porta proxy configurata in 1..65535, oppure 0 in connessione diretta. Non è la porta del server di gioco.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ProxyPort`.




## Esempi

### UO.ProxyPort — 1

```vb
# UO.ProxyPort — 1
#
# Legge la porta proxy del profilo corrente per verificare host e porta.
#
# Integer: porta proxy configurata in 1..65535, oppure 0 in connessione diretta. Non è la porta
# del server di gioco.

SUB Main()
    # Main restituisce l’impostazione corrente. Per proxy.example.invalid:1080:
    # "proxy.example.invalid", 1080, UseProxy = 1. In diretto: "", 0, 0. Il dominio è un segnaposto,
    # non un proxy disponibile.

    RETURN UO.ProxyPort()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Main restituisce l’impostazione corrente. Per proxy.example.invalid:1080: "proxy.example.invalid", 1080, UseProxy = 1. In diretto: "", 0, 0. Il dominio è un segnaposto, non un proxy disponibile.

### UO.ProxyPort — 2

```vb
# UO.ProxyPort — 2
#
# Legge la porta proxy del profilo corrente per verificare host e porta.
#
# Integer: porta proxy configurata in 1..65535, oppure 0 in connessione diretta. Non è la porta
# del server di gioco.

SUB Main()
    # RouteLabel crea host:porta oppure "direct" senza leggere account o password.

    RETURN RouteLabel()
END SUB

SUB RouteLabel()
    IF UO.UseProxy() THEN
        RETURN UO.ProxyIP() + ":" + CStr(UO.ProxyPort())
    END IF
    RETURN "direct"
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- RouteLabel crea host:porta oppure "direct" senza leggere account o password.

### UO.ProxyPort — 3

```vb
# UO.ProxyPort — 3
#
# Legge la porta proxy del profilo corrente per verificare host e porta.
#
# Integer: porta proxy configurata in 1..65535, oppure 0 in connessione diretta. Non è la porta
# del server di gioco.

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

[Русский](API-UO-ProxyPort) · [English](API-UO-ProxyPort-en) · [Українська](API-UO-ProxyPort-uk) · [Français](API-UO-ProxyPort-fr) · [Deutsch](API-UO-ProxyPort-de) · [Italiano](API-UO-ProxyPort-it) · [Español](API-UO-ProxyPort-es) · [繁體中文](API-UO-ProxyPort-zh-tw) · [日本語](API-UO-ProxyPort-ja) · [한국어](API-UO-ProxyPort-ko)

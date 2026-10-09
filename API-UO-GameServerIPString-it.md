# UO.GameServerIPString

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l'indirizzo del server configurato dalle impostazioni globali del client.

## Sintassi esatta

```text
UO.GameServerIPString() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

String - Settings.GlobalSettings.IP o una stringa vuota se non è presente alcun valore.

## Comportamento

- GameServerAddress nell'attuale bridge legge l'impostazione globale IP. Questa non è una richiesta DNS/rete, né sta controllando l'indirizzo dell'effettivo peer; una sessione del gestore può avere i propri parametri di connessione.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge l'indirizzo del server configurato dalle impostazioni globali del client. GameServerAddress nell'attuale bridge legge l'impostazione globale IP. Questa non è una richiesta DNS/rete, né sta controllando l'indirizzo dell'effettivo peer; una sessione del gestore può avere i propri parametri di connessione.

```csharp
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Risultato del comando esterno: String - Settings.GlobalSettings.IP o una stringa vuota se non è presente alcun valore.


## Esempi

### Leggi l'indirizzo

```vb
# Leggi l'indirizzo
#
# Legge l'indirizzo del server configurato dalle impostazioni globali del client.
#
# String - Settings.GlobalSettings.IP o una stringa vuota se non è presente alcun valore.

SUB Main()
    # Restituisce l'impostazione globale corrente IP.

    # Restituisce l'impostazione globale corrente IP.
    VAR address = UO.GameServerIPString()
    UO.Print(address)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Restituisce l'impostazione globale corrente IP.

### Controlla l'indirizzo vuoto

```vb
# Controlla l'indirizzo vuoto
#
# Legge l'indirizzo del server configurato dalle impostazioni globali del client.
#
# String - Settings.GlobalSettings.IP o una stringa vuota se non è presente alcun valore.

SUB Main()
    # Un valore vuoto indica nessuna configurazione e non un errore di rete misurato.

    # Un valore vuoto indica nessuna configurazione e non un errore di rete misurato.
    VAR address = UO.GameServerIPString()
    IF Len(address) = 0 THEN
        UO.Print('no configured address')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un valore vuoto indica nessuna configurazione e non un errore di rete misurato.

### Salva foto

```vb
# Salva foto
#
# Legge l'indirizzo del server configurato dalle impostazioni globali del client.
#
# String - Settings.GlobalSettings.IP o una stringa vuota se non è presente alcun valore.

SUB Main()
    # La variabile memorizza la stringa ottenuta dalla prima chiamata.

    # La variabile memorizza la stringa ottenuta dalla prima chiamata.
    VAR address = UO.GameServerIPString()
    WAIT(100)
    UO.Print(address)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La variabile memorizza la stringa ottenuta dalla prima chiamata.

---

[ru](API-UO-GameServerIPString) · [en](API-UO-GameServerIPString-en) · [uk](API-UO-GameServerIPString-uk) · [de](API-UO-GameServerIPString-de) · [fr](API-UO-GameServerIPString-fr) · [it](API-UO-GameServerIPString-it) · [es](API-UO-GameServerIPString-es) · [zh-tw](API-UO-GameServerIPString-zh-tw) · [ja](API-UO-GameServerIPString-ja) · [ko](API-UO-GameServerIPString-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

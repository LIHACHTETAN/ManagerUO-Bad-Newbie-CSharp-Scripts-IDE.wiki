# UO.GetStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Invia una richiesta di stato del server allo mobile specificato.

## Sintassi esatta

```text
UO.GetStatus(id:Integer) -> Unit
UO.GetStatus(id:String) -> Unit
```

## Parametri

- `id` — Oggetto Serial o nome supportato self/backpack/lasttarget/oggetto salvato; stringhe numeriche e stringhe 0x sono consentite da runtime.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Il modulo String risolve il nome tramite GetObject; Il modulo Integer trasferisce direttamente serial. Bridge chiama GameActions.RequestMobileStatus(world,serial,true). Il comando non restituisce dati e non attende una risposta. Leggi GetHP/GetMaxHP e altri getters separatamente dopo l'aggiornamento mondiale.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetStatus

Invia una richiesta di stato del server allo mobile specificato. Il modulo String risolve il nome tramite GetObject; Il modulo Integer trasferisce direttamente serial. Bridge chiama GameActions.RequestMobileStatus(world,serial,true). Il comando non restituisce dati e non attende una risposta. Leggi GetHP/GetMaxHP e altri getters separatamente dopo l'aggiornamento mondiale.

```csharp
public void GetStatus(string id) => GetStatus(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetStatus`.

#### 2. GetStatus

Il metodo `GetStatus` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetStatus`.

```csharp
public void GetStatus(int id) => bridge.GetStatus(id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetStatus`.

#### 3. GetStatus

Il metodo `GetStatus` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void GetStatus(int id)
        {
            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetStatus`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Richiedi il tuo stato

```vb
# Richiedi il tuo stato
#
# Invia una richiesta di stato del server allo mobile specificato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Una richiesta di stato viene inviata senza attendere una risposta.

    # Una richiesta di stato viene inviata senza attendere una risposta.
    UO.GetStatus('self')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Una richiesta di stato viene inviata senza attendere una risposta.

### Richiesta per serial

```vb
# Richiesta per serial
#
# Invia una richiesta di stato del server allo mobile specificato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il modulo Integer invia la stessa richiesta.

    # Il modulo Integer invia la stessa richiesta.
    VAR id = UO.Self()
    UO.GetStatus(id)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il modulo Integer invia la stessa richiesta.

### Lettura dopo una pausa

```vb
# Lettura dopo una pausa
#
# Invia una richiesta di stato del server allo mobile specificato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Una pausa non garantisce una nuova risposta; getters restituisce il modello locale corrente.

    # Una pausa non garantisce una nuova risposta; getters restituisce il modello locale corrente.
    UO.GetStatus('self')
    WAIT(500)
    UO.Print(STR(UO.GetHP())+'/'+STR(UO.GetMaxHP()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Una pausa non garantisce una nuova risposta; getters restituisce il modello locale corrente.

---

[ru](API-UO-GetStatus) · [en](API-UO-GetStatus-en) · [uk](API-UO-GetStatus-uk) · [de](API-UO-GetStatus-de) · [fr](API-UO-GetStatus-fr) · [it](API-UO-GetStatus-it) · [es](API-UO-GetStatus-es) · [zh-tw](API-UO-GetStatus-zh-tw) · [ja](API-UO-GetStatus-ja) · [ko](API-UO-GetStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

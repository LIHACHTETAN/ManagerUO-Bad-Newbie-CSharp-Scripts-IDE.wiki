# UO.Bow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Invia l'azione del carattere bow tramite GameActions.EmoteAction.

## Sintassi esatta

```text
UO.Bow() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Questa è l'animazione/azione del personaggio. Il comando non restituisce una conferma del server e non attende il completamento dell'animazione.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Invia l'azione del personaggio bow attraverso GameActions.EmoteAction. In questa fase vengono chiamati `Bow`. Questa è l'animazione/azione del personaggio. Il comando non restituisce una conferma del server e non attende il completamento dell'animazione.

```csharp
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. Bow

Il metodo `Bow` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Bow`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Arco

```vb
# Arco
#
# Invia l'azione del carattere bow tramite GameActions.EmoteAction.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Invia un inchino.

    # Invia un inchino.
    UO.Bow()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Invia un inchino.

### Inchino alla connessione

```vb
# Inchino alla connessione
#
# Invia l'azione del carattere bow tramite GameActions.EmoteAction.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il controllo della connessione precede l'invio dell'azione.

    # Il controllo della connessione precede l'invio dell'azione.
    IF UO.Connected THEN
        UO.Bow()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il controllo della connessione precede l'invio dell'azione.

### Procedura di benvenuto

```vb
# Procedura di benvenuto
#
# Invia l'azione del carattere bow tramite GameActions.EmoteAction.
#
# Unit - Non esiste alcun valore restituito.

SUB Greet()
    # Invia un inchino senza attendere l'animazione.
    UO.Bow()
END SUB

SUB Main()
    # La procedura completamente dichiarata invia la stessa azione.

    Greet()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La procedura completamente dichiarata invia la stessa azione.

---

[ru](API-UO-Bow) · [en](API-UO-Bow-en) · [uk](API-UO-Bow-uk) · [de](API-UO-Bow-de) · [fr](API-UO-Bow-fr) · [it](API-UO-Bow-it) · [es](API-UO-Bow-es) · [zh-tw](API-UO-Bow-zh-tw) · [ja](API-UO-Bow-ja) · [ko](API-UO-Bow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

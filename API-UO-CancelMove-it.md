# UO.CancelMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Disabilita consentendo ulteriori spostamenti da parte dello script attraverso MoveOff.

## Sintassi esatta

```text
UO.CancelMove() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Chiama MoveOff, che mette runtime/manager nello stato MoveEnabled=false. Per abilitare nuovamente il movimento, è necessario MoveOn. Il comando non esegue il rollback dei passaggi già inviati.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Disabilita consentendo ulteriori spostamenti da parte dello script attraverso MoveOff. Chiama MoveOff, che mette runtime/manager nello stato MoveEnabled=false. Per abilitare nuovamente il movimento, è necessario MoveOn. Il comando non esegue il rollback dei passaggi già inviati.

```csharp
case "cancelmove": MoveOff(); break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. MoveOff

Il metodo `MoveOff` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `EnableMove`.

```csharp
public void MoveOff() => bridge.EnableMove(false);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `MoveOff`.

#### 3. EnableMove

Il metodo `EnableMove` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `MoveEnabled` viene letto o modificato.

```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `EnableMove`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Negare il movimento

```vb
# Negare il movimento
#
# Disabilita consentendo ulteriori spostamenti da parte dello script attraverso MoveOff.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # I seguenti comandi di movimento rispettano la risoluzione disattivata.

    # I seguenti comandi di movimento rispettano la risoluzione disattivata.
    UO.CancelMove()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- I seguenti comandi di movimento rispettano la risoluzione disattivata.

### Consentire nuovamente il movimento

```vb
# Consentire nuovamente il movimento
#
# Disabilita consentendo ulteriori spostamenti da parte dello script attraverso MoveOff.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # MoveOn ripristina chiaramente la risoluzione.

    # MoveOn ripristina chiaramente la risoluzione.
    UO.CancelMove()
    UO.MoveOn()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- MoveOn ripristina chiaramente la risoluzione.

### Arresto protettivo in assenza di connessione

```vb
# Arresto protettivo in assenza di connessione
#
# Disabilita consentendo ulteriori spostamenti da parte dello script attraverso MoveOff.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Una connessione disconnessa viene utilizzata come condizione per impedire i passaggi
    # successivi.

    # Una connessione disconnessa viene utilizzata come condizione per impedire i passaggi successivi.
    IF NOT UO.Connected THEN
        UO.CancelMove()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Una connessione disconnessa viene utilizzata come condizione per impedire i passaggi successivi.

---

[ru](API-UO-CancelMove) · [en](API-UO-CancelMove-en) · [uk](API-UO-CancelMove-uk) · [de](API-UO-CancelMove-de) · [fr](API-UO-CancelMove-fr) · [it](API-UO-CancelMove-it) · [es](API-UO-CancelMove-es) · [zh-tw](API-UO-CancelMove-zh-tw) · [ja](API-UO-CancelMove-ja) · [ko](API-UO-CancelMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

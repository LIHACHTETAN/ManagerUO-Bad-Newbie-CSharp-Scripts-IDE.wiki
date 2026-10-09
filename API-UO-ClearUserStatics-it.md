# UO.ClearUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Elimina tutte le voci dell'utente static runtime e gli oggetti del gestore statico locale.

## Sintassi esatta

```text
UO.ClearUserStatics() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- State.UserStatics e gli oggetti manager vengono cancellati. I file della mappa caricati e gli elementi del real server non vengono eliminati.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Elimina tutte le voci static runtime dell'utente e gli oggetti del gestore statico locale. In questa fase vengono chiamati `ClearUserStatics`. Lo stato di `UserStatics` viene letto o modificato. State.UserStatics e gli oggetti manager vengono cancellati. I file della mappa caricati e gli elementi del real server non vengono eliminati.

```csharp
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ClearUserStatics

Il metodo `ClearUserStatics` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ClearUserStatics`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Stato chiaro

```vb
# Stato chiaro
#
# Elimina tutte le voci dell'utente static runtime e gli oggetti del gestore statico locale.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Elimina tutte le voci dell'utente static runtime e gli oggetti del gestore statico locale.

    # Elimina tutte le voci dell'utente static runtime e gli oggetti del gestore statico locale.
    UO.ClearUserStatics()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Elimina tutte le voci dell'utente static runtime e gli oggetti del gestore statico locale.

### Cancella dopo la configurazione

```vb
# Cancella dopo la configurazione
#
# Elimina tutte le voci dell'utente static runtime e gli oggetti del gestore statico locale.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Aggiungi uno statico locale sulla cella corrente, quindi rimuovi tutti gli statici
    # personalizzati.

    # Aggiungi uno statico locale sulla cella corrente, quindi rimuovi tutti gli statici personalizzati.
    VAR localStatic = UO.AddUserStatic(0x0CCA,UO.GetX(),UO.GetY(),UO.GetZ(),0,UO.WorldNum())
    UO.ClearUserStatics()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Aggiungi uno statico locale sulla cella corrente, quindi rimuovi tutti gli statici personalizzati.

### Ri-pulizia

```vb
# Ri-pulizia
#
# Elimina tutte le voci dell'utente static runtime e gli oggetti del gestore statico locale.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.
    UO.ClearUserStatics()
    UO.ClearUserStatics()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

---

[ru](API-UO-ClearUserStatics) · [en](API-UO-ClearUserStatics-en) · [uk](API-UO-ClearUserStatics-uk) · [de](API-UO-ClearUserStatics-de) · [fr](API-UO-ClearUserStatics-fr) · [it](API-UO-ClearUserStatics-it) · [es](API-UO-ClearUserStatics-es) · [zh-tw](API-UO-ClearUserStatics-zh-tw) · [ja](API-UO-ClearUserStatics-ja) · [ko](API-UO-ClearUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

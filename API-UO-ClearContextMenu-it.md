# UO.ClearContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove il modello di menu contestuale locale corrente.

## Sintassi esatta

```text
UO.ClearContextMenu() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Chiama Dispose da ServerMenus.Context se esiste un modello; dopo la richiesta successiva potrebbe apparire un nuovo menu del server. Questo non è CloseMenu.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Rimuove il modello di menu contestuale locale corrente. In questa fase vengono chiamati `ClearContextMenu`. Chiama Dispose da ServerMenus.Context se esiste un modello; dopo la richiesta successiva potrebbe apparire un nuovo menu del server. Questo non è CloseMenu.

```csharp
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ClearContextMenu

Il metodo `ClearContextMenu` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ClearContextMenu`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Stato chiaro

```vb
# Stato chiaro
#
# Rimuove il modello di menu contestuale locale corrente.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Rimuove il modello di menu contestuale locale corrente.

    # Rimuove il modello di menu contestuale locale corrente.
    UO.ClearContextMenu()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rimuove il modello di menu contestuale locale corrente.

### Cancella dopo la configurazione

```vb
# Cancella dopo la configurazione
#
# Rimuove il modello di menu contestuale locale corrente.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Rimuovi il menu contestuale locale dopo aver letto l'istantanea.

    # Rimuovi il menu contestuale locale dopo aver letto l'istantanea.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rimuovi il menu contestuale locale dopo aver letto l'istantanea.

### Ri-pulizia

```vb
# Ri-pulizia
#
# Rimuove il modello di menu contestuale locale corrente.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.
    UO.ClearContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

---

[ru](API-UO-ClearContextMenu) · [en](API-UO-ClearContextMenu-en) · [uk](API-UO-ClearContextMenu-uk) · [de](API-UO-ClearContextMenu-de) · [fr](API-UO-ClearContextMenu-fr) · [it](API-UO-ClearContextMenu-it) · [es](API-UO-ClearContextMenu-es) · [zh-tw](API-UO-ClearContextMenu-zh-tw) · [ja](API-UO-ClearContextMenu-ja) · [ko](API-UO-ClearContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

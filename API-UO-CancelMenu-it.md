# UO.CancelMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove tutti i vecchi menu del server client hooks automatico registrato.

## Sintassi esatta

```text
UO.CancelMenu() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Chiama il manager ClearMenuHooks. Rimuove le regole di selezione una tantum e persistenti, incluse AutoMenu e WaitMenu. Questo comando non chiude i menu già aperti; A questo scopo viene utilizzato CloseMenu.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Rimuove tutti i vecchi menu del server client hooks automatico registrato. In questa fase vengono chiamati `ClearMenuHooks`. Chiama il responsabile ClearMenuHooks. Rimuove le regole di selezione una tantum e persistenti, incluse AutoMenu e WaitMenu. Questo comando non chiude i menu già aperti; A questo scopo viene utilizzato CloseMenu.

```csharp
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. ClearMenuHooks

Il metodo `ClearMenuHooks` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ClearMenuHooks`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Rimuovi tutti gli hooks

```vb
# Rimuovi tutti gli hooks
#
# Rimuove tutti i vecchi menu del server client hooks automatico registrato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione vale per l'intero set di client menu hooks.

    # La cancellazione vale per l'intero set di client menu hooks.
    UO.CancelMenu()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione vale per l'intero set di client menu hooks.

### Limitare l'azione AutoMenu

```vb
# Limitare l'azione AutoMenu
#
# Rimuove tutti i vecchi menu del server client hooks automatico registrato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Hook viene immediatamente cancellato; i menu abbinati futuri non verranno più selezionati
    # automaticamente.

    # Hook viene immediatamente cancellato; i menu abbinati futuri non verranno più selezionati automaticamente.
    UO.AutoMenu('Choose material', 'Iron')
    UO.CancelMenu()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Hook viene immediatamente cancellato; i menu abbinati futuri non verranno più selezionati automaticamente.

### Interrompe la selezione automatica e chiude il menu

```vb
# Interrompe la selezione automatica e chiude il menu
#
# Rimuove tutti i vecchi menu del server client hooks automatico registrato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il primo comando rimuove hooks; il secondo cancella separatamente i vecchi menù aperti.

    # Il primo comando rimuove hooks; il secondo cancella separatamente i vecchi menù aperti.
    UO.CancelMenu()
    UO.CloseMenu()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il primo comando rimuove hooks; il secondo cancella separatamente i vecchi menù aperti.

---

[ru](API-UO-CancelMenu) · [en](API-UO-CancelMenu-en) · [uk](API-UO-CancelMenu-uk) · [de](API-UO-CancelMenu-de) · [fr](API-UO-CancelMenu-fr) · [it](API-UO-CancelMenu-it) · [es](API-UO-CancelMenu-es) · [zh-tw](API-UO-CancelMenu-zh-tw) · [ja](API-UO-CancelMenu-ja) · [ko](API-UO-CancelMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

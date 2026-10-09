# UO.CloseMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cancella tutti i menu del vecchio server attivi tramite CancelForYoko.

## Sintassi esatta

```text
UO.CloseMenu() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Scorre lo snapshot ServerMenus ed elimina ogni modello. Non elimina menu hooks automatico e non chiude le finestre gump/interface casuali.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Cancella tutti i menu del vecchio server attivi tramite CancelForYoko. In questa fase vengono chiamati `CloseMenu`. Scorre lo snapshot ServerMenus ed elimina ogni modello. Non elimina menu hooks automatico e non chiude le finestre gump/interface casuali.

```csharp
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. CloseMenu

Il metodo `CloseMenu` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void CloseMenu() => Invoke(() =>
        {
            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())
                menu.CancelForYoko();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CloseMenu`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Annulla i menu aperti

```vb
# Annulla i menu aperti
#
# Cancella tutti i menu del vecchio server attivi tramite CancelForYoko.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione si applica ai vecchi menu MenuGump/server.

    # La cancellazione si applica ai vecchi menu MenuGump/server.
    UO.CloseMenu()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione si applica ai vecchi menu MenuGump/server.

### Rimuovere hooks e annullare il menu

```vb
# Rimuovere hooks e annullare il menu
#
# Cancella tutti i menu del vecchio server attivi tramite CancelForYoko.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La selezione automatica e i menu aperti sono gestiti da comandi separati.

    # La selezione automatica e i menu aperti sono gestiti da comandi separati.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La selezione automatica e i menu aperti sono gestiti da comandi separati.

### Annulla dopo la visione

```vb
# Annulla dopo la visione
#
# Cancella tutti i menu del vecchio server attivi tramite CancelForYoko.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Un'istantanea dell'elenco viene salvata in items anche dopo aver annullato il menu.

    # Un'istantanea dell'elenco viene salvata in items anche dopo aver annullato il menu.
    VAR items = UO.GetLastMenuItems()
    UO.Print(STR(GetArrayLength(items)))
    UO.CloseMenu()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un'istantanea dell'elenco viene salvata in items anche dopo aver annullato il menu.

---

[ru](API-UO-CloseMenu) · [en](API-UO-CloseMenu-en) · [uk](API-UO-CloseMenu-uk) · [de](API-UO-CloseMenu-de) · [fr](API-UO-CloseMenu-fr) · [it](API-UO-CloseMenu-it) · [es](API-UO-CloseMenu-es) · [zh-tw](API-UO-CloseMenu-zh-tw) · [ja](API-UO-CloseMenu-ja) · [ko](API-UO-CloseMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.ClearGumpsIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cancella entrambi i set di gump ID e gump serial runtime ignorati.

## Sintassi esatta

```text
UO.ClearGumpsIgnore() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Non chiude le finestre. Dopo la cancellazione, GetGumpInfo può nuovamente restituire un'istantanea dello gump precedentemente ignorato.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Cancella entrambi i set di gump ID e gump serial runtime ignorati. Lo stato di `IgnoredGumpIds`, `IgnoredGumpSerials` viene letto o modificato. Non chiude le finestre. Dopo la cancellazione, GetGumpInfo può nuovamente restituire un'istantanea dello gump precedentemente ignorato.

```csharp
case "cleargumpsignore":
                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Stato chiaro

```vb
# Stato chiaro
#
# Cancella entrambi i set di gump ID e gump serial runtime ignorati.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Cancella entrambi i set di gump ID e gump serial runtime ignorati.

    # Cancella entrambi i set di gump ID e gump serial runtime ignorati.
    UO.ClearGumpsIgnore()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cancella entrambi i set di gump ID e gump serial runtime ignorati.

### Cancella dopo la configurazione

```vb
# Cancella dopo la configurazione
#
# Cancella entrambi i set di gump ID e gump serial runtime ignorati.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Rimuovi la regola di ignoranza aggiunta.

    # Rimuovi la regola di ignoranza aggiunta.
    UO.AddGumpIgnoreByID(0x1234)
    UO.ClearGumpsIgnore()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rimuovi la regola di ignoranza aggiunta.

### Ri-pulizia

```vb
# Ri-pulizia
#
# Cancella entrambi i set di gump ID e gump serial runtime ignorati.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.
    UO.ClearGumpsIgnore()
    UO.ClearGumpsIgnore()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

---

[ru](API-UO-ClearGumpsIgnore) · [en](API-UO-ClearGumpsIgnore-en) · [uk](API-UO-ClearGumpsIgnore-uk) · [de](API-UO-ClearGumpsIgnore-de) · [fr](API-UO-ClearGumpsIgnore-fr) · [it](API-UO-ClearGumpsIgnore-it) · [es](API-UO-ClearGumpsIgnore-es) · [zh-tw](API-UO-ClearGumpsIgnore-zh-tw) · [ja](API-UO-ClearGumpsIgnore-ja) · [ko](API-UO-ClearGumpsIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

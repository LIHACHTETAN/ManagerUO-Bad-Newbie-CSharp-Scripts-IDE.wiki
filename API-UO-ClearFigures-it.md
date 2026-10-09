# UO.ClearFigures

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Elimina tutte le forme mappa personalizzate e le relative voci runtime.

## Sintassi esatta

```text
UO.ClearFigures() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Cancella WorldMapGump.ClearYokoMapFigures e state.MapFigures. La mappa base e UserStatics non vengono modificate.
- ClearYokoMapFigures cancella la raccolta statica WorldMapGump nel processo, quindi il comando cancella MapFigures dal suo runtime state. L'ambito della pulizia è determinato dalla raccolta client complessiva, non solo dal nome dello script chiamante.
- I normali segnaposti utente della mappa (userMarkers.usr) vengono conservati.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Elimina tutte le forme mappa personalizzate e le relative voci runtime. In questa fase vengono chiamati `ClearMapFigures`. Lo stato di `MapFigures` viene letto o modificato. Pulisce WorldMapGump.ClearYokoMapFigures e state.MapFigures. La mappa base e UserStatics non vengono modificate. I normali segnaposti utente della mappa (userMarkers.usr) vengono conservati.

```csharp
case "clearfigures":
                    bridge.ClearMapFigures();
                    state.MapFigures.Clear();
                    return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ClearMapFigures

Il metodo `ClearMapFigures` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ClearMapFigures`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Stato chiaro

```vb
# Stato chiaro
#
# Elimina tutte le forme mappa personalizzate e le relative voci runtime.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Elimina tutte le forme mappa personalizzate e le relative voci runtime.

    # Elimina tutte le forme mappa personalizzate e le relative voci runtime.
    UO.ClearFigures()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Elimina tutte le forme mappa personalizzate e le relative voci runtime.

### Cancella dopo la configurazione

```vb
# Cancella dopo la configurazione
#
# Elimina tutte le forme mappa personalizzate e le relative voci runtime.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Crea una forma locale per la mappa corrente, quindi elimina tutte le forme personalizzate.

    # Crea una forma locale per la mappa corrente, quindi elimina tutte le forme personalizzate.
    DIM figure(9)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = figure[2] + 1
    figure[5] = figure[3] + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    VAR figureId = UO.AddFigure(figure)
    UO.ClearFigures()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Crea una forma locale per la mappa corrente, quindi elimina tutte le forme personalizzate.

### Ri-pulizia

```vb
# Ri-pulizia
#
# Elimina tutte le forme mappa personalizzate e le relative voci runtime.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.
    UO.ClearFigures()
    UO.ClearFigures()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

---

[ru](API-UO-ClearFigures) · [en](API-UO-ClearFigures-en) · [uk](API-UO-ClearFigures-uk) · [de](API-UO-ClearFigures-de) · [fr](API-UO-ClearFigures-fr) · [it](API-UO-ClearFigures-it) · [es](API-UO-ClearFigures-es) · [zh-tw](API-UO-ClearFigures-zh-tw) · [ja](API-UO-ClearFigures-ja) · [ko](API-UO-ClearFigures-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

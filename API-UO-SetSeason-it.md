# UO.SetSeason

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cambia localmente la stagione visualizzata.

## Sintassi esatta

```text
UO.SetSeason(season:Any) -> Unit
```

## Parametri

- `season` — Integer: 0..4; i valori sotto 0/sopra 4 sono limitati al confine più vicino. Il numero corrisponde a enum Season del cliente.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.SetSeason chiama _world.ChangeSeason((Season)clamp(season,0,4), -1). Questa è una visualizzazione del mondo del cliente e non una richiesta di cambiare la stagione del server.
- I dati del server potrebbero successivamente cambiare nuovamente la stagione. Il comando non modifica la mappa, il meteo del server o la data del calendario.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Cambia localmente la stagione visualizzata.

Bridge.SetSeason chiama _world.ChangeSeason((Season)clamp(season,0,4), -1). Questa è una visualizzazione del mondo del cliente e non una richiesta di cambiare la stagione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. SetSeason

Bridge.SetSeason chiama _world.ChangeSeason((Season)clamp(season,0,4), -1). Questa è una visualizzazione del mondo del cliente e non una richiesta di cambiare la stagione del server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetSeason`.

I dati del server potrebbero successivamente cambiare nuovamente la stagione. Il comando non modifica la mappa, il meteo del server o la data del calendario.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Cambia localmente la stagione visualizzata.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Cambia localmente la stagione visualizzata.

    # Cambia localmente la stagione visualizzata.
    UO.SetSeason(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cambia localmente la stagione visualizzata.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Cambia localmente la stagione visualizzata.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.SetSeason chiama _world.ChangeSeason((Season)clamp(season,0,4), -1). Questa è una visualizzazione
    # il mondo del cliente e non una richiesta di cambiare la stagione del server.

    # Bridge.SetSeason chiama _world.ChangeSeason((Season)clamp(season,0,4), -1). Questa è una visualizzazione del mondo del cliente e non una richiesta di cambiare la stagione del server.
    UO.SetSeason(4)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.SetSeason chiama _world.ChangeSeason((Season)clamp(season,0,4), -1). Questa è una visualizzazione del mondo del cliente e non una richiesta di cambiare la stagione del server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Cambia localmente la stagione visualizzata.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # I dati del server potrebbero successivamente cambiare nuovamente la stagione. Il comando non modifica la mappa o il meteo del server
    # o data di calendario.

    # I dati del server potrebbero successivamente cambiare nuovamente la stagione. Il comando non modifica la mappa, il meteo del server o la data del calendario.
    UO.SetSeason(99)
    UO.Print("Season clamped to 4")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- I dati del server potrebbero successivamente cambiare nuovamente la stagione. Il comando non modifica la mappa, il meteo del server o la data del calendario.

---

[ru](API-UO-SetSeason) · [en](API-UO-SetSeason-en) · [uk](API-UO-SetSeason-uk) · [de](API-UO-SetSeason-de) · [fr](API-UO-SetSeason-fr) · [it](API-UO-SetSeason-it) · [es](API-UO-SetSeason-es) · [zh-tw](API-UO-SetSeason-zh-tw) · [ja](API-UO-SetSeason-ja) · [ko](API-UO-SetSeason-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

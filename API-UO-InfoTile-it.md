# UO.InfoTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Mostra informazioni sull'oggetto terrestre/statico della mappa corrente.

## Sintassi esatta

```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

## Parametri

- `x` — Coordinata mondiale X. Nella forma ad argomento singolo, Y viene preso dal carattere.
- `y` — Coordinata mondiale Y. Due argomenti specificano X/Y; Questo comando non ha i parametri Z o map.

## Restituisce

Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type, quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

## Comportamento

- Un comando interattivo senza argomenti apre l'ambito per ground/static; La selezione dell'oggetto o del personaggio viene rifiutata. Il riquadro selezionato viene visualizzato nella finestra e nel diario.
- Uno script normale senza argomenti legge X/Y di un carattere senza ambito. Le forme delle coordinate cercano specificamente il terreno (Land) della cella specificata: non selezionano il livello statico su Z.
- Nella modalità di comando, nella finestra viene mostrato anche il terreno trovato. In uno script normale, le informazioni vengono inviate al registro. Per leggere i record statici in un array, utilizzare GetStaticTileData/GetWorldCell.
- La mappa deve essere caricata. Se non c'è terreno, non verrà restituito alcun oggetto: verrà visualizzato un messaggio.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Mostra informazioni sull'oggetto terrestre/statico della mappa corrente.

Moduli registrati:
```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

Un comando interattivo senza argomenti apre l'ambito per ground/static; La selezione dell'oggetto o del personaggio viene rifiutata. Il riquadro selezionato viene visualizzato nella finestra e nel diario.

Frammento testato C#:
```csharp
case "infotile":
                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)
                        break;
                    SystemMessage(bridge.GetTileInfoText(
                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),
                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),
                        bridge.WorldNumber));
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveTileInfoTarget

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Uno script regolare senza argomenti legge X/Y di un carattere senza ambito. Le forme delle coordinate cercano specificamente il terreno (Land) della cella specificata: non selezionano il livello statico su Z.

Frammento testato C#:
```csharp
public int RequestInteractiveTileInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected != null && selected is not Entity;
                    string result = valid
                        ? FormatTileInfo(selected, _world.MapIndex)
                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Tile Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");
                return 1;
            });
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RequestInteractiveTileInfoTarget`.

#### 3. GetTileInfoText

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Nella modalità di comando, nella finestra viene mostrato anche il terreno trovato. In uno script normale, le informazioni vengono inviate al registro. Per leggere i record statici in un array, utilizzare GetStaticTileData/GetWorldCell.

Frammento testato C#:
```csharp
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.";

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land)
                {
                    string result = FormatTileInfo(tile, map);
                    OpenInteractiveInfoGump("Basic Tile Information", result);
                    return result;
                }
            }
            return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.";
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetTileInfoText`.

#### 4. GetX

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La mappa deve essere caricata. Se non c'è terreno, non verrà restituito alcun oggetto: verrà visualizzato un messaggio.

Frammento testato C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

#### 5. GetY

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La mappa deve essere caricata. Se non c'è terreno, non verrà restituito alcun oggetto: verrà visualizzato un messaggio.

Frammento testato C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type, quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.


## Esempi

### Il terreno sotto il personaggio

```vb
# Il terreno sotto il personaggio
#
# Mostra informazioni sull'oggetto terrestre/statico della mappa corrente.
#
# Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type,
# quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

SUB Main()
    # Non ci sono argomenti; nella procedura X/Y vengono presi dal carattere.
    # Si tratta di informazioni in uscita, non di Array o del numero di livello.

    UO.InfoTile()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti; nella procedura X/Y vengono presi dal carattere.
- Si tratta di informazioni in uscita, non di Array o del numero di livello.

### Cella specificata

```vb
# Cella specificata
#
# Mostra informazioni sull'oggetto terrestre/statico della mappa corrente.
#
# Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type,
# quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

SUB Main()
    # x=1445, y=1690 — cella della carta corrente.
    # Il comando descrive il terreno di questa cella; per un oggetto statico è necessaria anche una selezione interattiva
    # API lettura statica.

    UO.InfoTile(1445, 1690)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- x=1445, y=1690 — cella della carta corrente.
- Il comando descrive il terreno di questa cella; per un oggetto statico è necessaria una selezione interattiva o API lettura statica.

### Cella vicina lungo X

```vb
# Cella vicina lungo X
#
# Mostra informazioni sull'oggetto terrestre/statico della mappa corrente.
#
# Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type,
# quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

SUB Main()
    # È stato trasmesso solo x; Y rimane la coordinata del personaggio.
    # Altezza e map non sono specificati come argomenti.

    VAR x = UO.GetX() + 1
    UO.InfoTile(x)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- È stato trasmesso solo x; Y rimane la coordinata del personaggio.
- Altezza e map non sono specificati come argomenti.

---

[ru](API-UO-InfoTile) · [en](API-UO-InfoTile-en) · [uk](API-UO-InfoTile-uk) · [de](API-UO-InfoTile-de) · [fr](API-UO-InfoTile-fr) · [it](API-UO-InfoTile-it) · [es](API-UO-InfoTile-es) · [zh-tw](API-UO-InfoTile-zh-tw) · [ja](API-UO-InfoTile-ja) · [ko](API-UO-InfoTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

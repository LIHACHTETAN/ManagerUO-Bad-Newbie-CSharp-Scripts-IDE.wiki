# UO.GetLandscapeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la terra di una cella della carta corrente.

## Sintassi esatta

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```

## Parametri

- `x` — X celle della mappa attualmente caricata; coordinate del mondo, non posizione all'interno del gump.
- `y` — Y celle della mappa attualmente caricata; coordinate del mondo, non posizione all'interno del gump.
- `map` — Numero della carta. Se questo argomento non è presente nel modulo selezionato, viene utilizzata la mappa corrente. Il vero client legge solo i riquadri dalla mappa attualmente caricata.

## Restituisce

Array da tre Integer: `[0] graphic` - type atterra; `[1] z` - altitudine mondiale della terra; `[2] flags`: bit 32 di ordine basso dei flag tiledata. Se la carta/tessera non è disponibile o non c'è terra, viene restituita una matrice vuota `[]`. Si tratta di un record semplice, non di un elenco di tre riquadri.

## Comportamento

- I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio.
- Gli indici degli array iniziano con 0. Controlla GetArrayLength prima di leggere il campo. Z significa altezza nel mondo; layer è di proprietà dell'apparecchiatura tiledata e index è il numero di serie della voce della cella.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetLandscapeTile

Legge la terra di una cella della carta corrente. In questa fase vengono chiamati `GetLandscapeTile`. I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio. Gli indici degli array iniziano con 0. Si prega di controllare GetArrayLength prima di leggere il campo. Z significa altezza nel mondo; layer è di proprietà dell'apparecchiatura di tiledata e index è il numero di serie della voce della cella.

```csharp
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetLandscapeTile`.

#### 2. GetLandscapeTile

Il metodo `GetLandscapeTile` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };
            }
            return Array.Empty<int>();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLandscapeTile`.

Risultato del team esterno: Array su tre Integer: `[0] graphic` - type atterra; `[1] z` - altitudine mondiale della terra; `[2] flags`: bit 32 di ordine basso dei flag tiledata. Se la carta/tessera non è disponibile o non c'è terra, viene restituita una matrice vuota `[]`. Si tratta di un record semplice, non di un elenco di tre riquadri.


## Esempi

### Mostra il terreno sotto il personaggio

```vb
# Mostra il terreno sotto il personaggio
#
# Legge la terra di una cella della carta corrente.
#
# Array da tre Integer: `[0] graphic` - type atterra; `[1] z` - altitudine mondiale della terra;
# `[2] flags`: bit 32 di ordine basso dei flag tiledata. Se la carta/tessera non è disponibile o
# non c'è terra, viene restituita una matrice vuota `[]`. Si tratta di un record semplice, non
# di un elenco di tre riquadri.

SUB Main()
    # x/y vengono presi dalla posizione del personaggio; map=WorldNum() seleziona la carta corrente.
    # Prima dell'indicizzazione viene verificata la presenza di tre campi; land[0] - graphic,
    # land[1] - Z.

    # x/y vengono presi dalla posizione del personaggio; map=WorldNum() seleziona la carta corrente.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Graphic: ' + CStr(land[0]))
        UO.Print('Ground Z: ' + CStr(land[1]))
    ELSE
        UO.Print('Land is unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- x/y vengono presi dalla posizione del personaggio; map=WorldNum() seleziona la carta corrente.
- Prima dell'indicizzazione viene verificata la presenza di tre campi; land[0] - graphic, land[1] - Z.

### Confronta l'altezza di una cella adiacente

```vb
# Confronta l'altezza di una cella adiacente
#
# Legge la terra di una cella della carta corrente.
#
# Array da tre Integer: `[0] graphic` - type atterra; `[1] z` - altitudine mondiale della terra;
# `[2] flags`: bit 32 di ordine basso dei flag tiledata. Se la carta/tessera non è disponibile o
# non c'è terra, viene restituita una matrice vuota `[]`. Si tratta di un record semplice, non
# di un elenco di tre riquadri.

SUB Main()
    # x+1 è una cella vicina, y e map sono preservate.
    # deltaZ mette a confronto la terra e il carattere. Questo non è un test di superabilità: i
    # ponti e la statica vengono conteggiati separatamente.

    # x+1 è una cella vicina, y e map sono preservate.
    VAR land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR deltaZ = land[1] - UO.GetZ()
        UO.Print('Ground height difference: ' + CStr(deltaZ))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- x+1 è una cella vicina, y e map sono preservate.
- deltaZ mette a confronto la terra e il carattere. Questo non è un test di superabilità: i ponti e la statica vengono conteggiati separatamente.

### Leggi il nome della terra trovata

```vb
# Leggi il nome della terra trovata
#
# Legge la terra di una cella della carta corrente.
#
# Array da tre Integer: `[0] graphic` - type atterra; `[1] z` - altitudine mondiale della terra;
# `[2] flags`: bit 32 di ordine basso dei flag tiledata. Se la carta/tessera non è disponibile o
# non c'è terra, viene restituita una matrice vuota `[]`. Si tratta di un record semplice, non
# di un elenco di tre riquadri.

SUB Main()
    # group=0 seleziona il terreno; land[0] - graphic.
    # GetTileName restituisce testo, mentre GetLandscapeTile restituisce un array.

    # group=0 seleziona il terreno; land[0] - graphic.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR name = UO.GetTileName(0, land[0])
        UO.Print(name)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- group=0 seleziona il terreno; land[0] - graphic.
- GetTileName restituisce testo, mentre GetLandscapeTile restituisce un array.

---

[ru](API-UO-GetLandscapeTile) · [en](API-UO-GetLandscapeTile-en) · [uk](API-UO-GetLandscapeTile-uk) · [de](API-UO-GetLandscapeTile-de) · [fr](API-UO-GetLandscapeTile-fr) · [it](API-UO-GetLandscapeTile-it) · [es](API-UO-GetLandscapeTile-es) · [zh-tw](API-UO-GetLandscapeTile-zh-tw) · [ja](API-UO-GetLandscapeTile-ja) · [ko](API-UO-GetLandscapeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

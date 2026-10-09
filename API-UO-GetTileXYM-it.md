# UO.GetTileXYM

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge lo graphic ID abbinato dalla catena di oggetti della cella della scheda di gioco attualmente caricata.

## Sintassi esatta

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```

## Parametri

- `x` — Coordinata X della cella, Integer.
- `y` — Coordinata Y della cella, Integer.
- `map` — Numero della carta; deve corrispondere a World.MapIndex e World.Map deve esistere.
- `tileStart` — Limite inferiore abilitato Graphic.
- `tileEnd` — Limite superiore incluso Graphic. L'intervallo inverso non viene riorganizzato e non produce corrispondenze.
- `uoPath` — L'impostazione di compatibilità viene convertita in String, ma l'attuale bridge non la utilizza e non carica l'altra cartella di file UO.

## Restituisce

Array Integer con quattro piatti [graphic,x,y,z,graphic,x,y,z,...]. L'errore della mappa fornisce un array vuoto e un messaggio; anche nessuna corrispondenza dà come risultato un array vuoto.

## Comportamento

- Segue World.Map.GetTile(x,y).TNext e controlla tileStart<=Graphic<=tileEnd. I tipi di oggetto non vengono filtrati separatamente: si tratta di una catena di celle, non solo di statics.
- Il comando legge la geometria caricata del client. I dati di un altro map/facet non sono caricati. Il parametro uoPath non viene utilizzato per scaricare file; il numero di voci è uguale alla lunghezza dell'array/4.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetTileXYM

Legge lo graphic ID abbinato dalla catena di oggetti della cella della scheda di gioco attualmente caricata. In questa fase vengono chiamati `GetTileXYM`. Segue World.Map.GetTile(x,y).TNext e controlla tileStart<=Graphic<=tileEnd. I tipi di oggetto non vengono filtrati separatamente: si tratta di una catena di celle, non solo di statics. Il comando legge la geometria caricata del client. I dati di un altro map/facet non sono caricati. Il parametro uoPath non viene utilizzato per scaricare file; il numero di voci è uguale alla lunghezza dell'array/4.

```csharp
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)
            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetTileXYM`.

#### 2. GetTileXYM

Il metodo `GetTileXYM` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)
                    continue;
                result.Add(tile.Graphic);
                result.Add(tile.X);
                result.Add(tile.Y);
                result.Add(tile.Z);
            }
            return result.ToArray();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetTileXYM`.

Risultato del comando esterno: Array Integer con quattro bemolle [graphic,x,y,z,graphic,x,y,z,...]. L'errore della mappa fornisce un array vuoto e un messaggio; anche nessuna corrispondenza dà come risultato un array vuoto.


## Esempi

### Tutti i grafici della cella corrente

```vb
# Tutti i grafici della cella corrente
#
# Legge lo graphic ID abbinato dalla catena di oggetti della cella della scheda di gioco
# attualmente caricata.
#
# Array Integer con quattro piatti [graphic,x,y,z,graphic,x,y,z,...]. L'errore della mappa
# fornisce un array vuoto e un messaggio; anche nessuna corrispondenza dà come risultato un
# array vuoto.

SUB Main()
    # Ogni voce richiede quattro Integer.

    # Ogni voce richiede quattro Integer.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    UO.Print(STR(GetArrayLength(tiles)/4))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ogni voce richiede quattro Integer.

### Stampa graphic e altezza

```vb
# Stampa graphic e altezza
#
# Legge lo graphic ID abbinato dalla catena di oggetti della cella della scheda di gioco
# attualmente caricata.
#
# Array Integer con quattro piatti [graphic,x,y,z,graphic,x,y,z,...]. L'errore della mappa
# fornisce un array vuoto e un messaggio; anche nessuna corrispondenza dà come risultato un
# array vuoto.

SUB Main()
    # Gli indici i e i+3 corrispondono a graphic e z di un record.

    # Gli indici i e i+3 corrispondono a graphic e z di un record.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    FOR i = 0 TO GetArrayLength(tiles)-1 STEP 4
        UO.Print(STR(tiles[i])+' '+STR(tiles[i+3]))
    NEXT
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Gli indici i e i+3 corrispondono a graphic e z di un record.

### Gamma inversa

```vb
# Gamma inversa
#
# Legge lo graphic ID abbinato dalla catena di oggetti della cella della scheda di gioco
# attualmente caricata.
#
# Array Integer con quattro piatti [graphic,x,y,z,graphic,x,y,z,...]. L'errore della mappa
# fornisce un array vuoto e un messaggio; anche nessuna corrispondenza dà come risultato un
# array vuoto.

SUB Main()
    # L'intervallo 100..99 non contiene graphic e produce un array vuoto.

    # L'intervallo 100..99 non contiene graphic e produce un array vuoto.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),100,99,'')
    UO.Print(STR(GetArrayLength(tiles)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'intervallo 100..99 non contiene graphic e produce un array vuoto.

---

[ru](API-UO-GetTileXYM) · [en](API-UO-GetTileXYM-en) · [uk](API-UO-GetTileXYM-uk) · [de](API-UO-GetTileXYM-de) · [fr](API-UO-GetTileXYM-fr) · [it](API-UO-GetTileXYM-it) · [es](API-UO-GetTileXYM-es) · [zh-tw](API-UO-GetTileXYM-zh-tw) · [ja](API-UO-GetTileXYM-ja) · [ko](API-UO-GetTileXYM-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

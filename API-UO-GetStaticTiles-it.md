# UO.GetStaticTiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge le voci sopra il suolo in una cella della mappa corrente.

## Sintassi esatta

```text
UO.GetStaticTiles(x:Any, y:Any, map:Any) -> Any
```

## Parametri

- `x` — X celle della mappa attualmente caricata; coordinate del mondo, non posizione all'interno del gump.
- `y` — Y celle della mappa attualmente caricata; coordinate del mondo, non posizione all'interno del gump.
- `map` — Numero della carta. Se questo argomento non è presente nel modulo selezionato, viene utilizzata la mappa corrente. Il vero client legge solo i riquadri dalla mappa attualmente caricata.

## Restituisce

Array è una sequenza piatta di Integer-triple `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Il numero di voci è uguale alla lunghezza dell'array /3. Per la voce i, graphic è in `[i*3]`, Z è in `[i*3+1]`, hue è in `[i*3+2]`. Un array vuoto significa nessuna voce o una scheda/cella inaccessibile. Serial e il numero del livello non vengono restituiti qui.

## Comportamento

- I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio.
- Gli indici degli array iniziano con 0. Controlla GetArrayLength prima di leggere il campo. Z significa altezza nel mondo; layer è di proprietà dell'apparecchiatura tiledata e index è il numero di serie della voce della cella.
- L'attuale bridge elenca Static, Multi e il mondo Item nella catena cellulare. Il nome del comando non limita il risultato esclusivamente ai record statics.mul. L'ordine della catena non garantisce l'ordinamento per Z.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetStaticTiles

Legge le voci sopra il suolo in una cella della mappa corrente. In questa fase vengono chiamati `GetStaticTiles`. I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio. Gli indici degli array iniziano con 0. Si prega di controllare GetArrayLength prima di leggere il campo. Z significa altezza nel mondo; layer è di proprietà dell'apparecchiatura di tiledata e index è il numero di serie della voce della cella. L'attuale bridge elenca Static, Multi e il mondo Item nella catena cellulare. Il nome del comando non limita il risultato esclusivamente ai record statics.mul. L'ordine della catena non garantisce l'ordinamento per Z.

```csharp
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetStaticTiles`.

#### 2. GetStaticTiles

Il metodo `GetStaticTiles` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetStaticTiles`.

Il risultato del comando esterno: Array è una sequenza piatta di Integer-triple `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Il numero di voci è uguale alla lunghezza dell'array /3. Per la voce i, graphic è in `[i*3]`, Z è in `[i*3+1]`, hue è in `[i*3+2]`. Un array vuoto significa nessuna voce o una scheda/cella inaccessibile. Serial e il numero del livello non vengono restituiti qui.


## Esempi

### Contare le voci delle celle

```vb
# Contare le voci delle celle
#
# Legge le voci sopra il suolo in una cella della mappa corrente.
#
# Array è una sequenza piatta di Integer-triple `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Il numero di voci è uguale alla lunghezza dell'array /3. Per la voce i, graphic è in `[i*3]`,
# Z è in `[i*3+1]`, hue è in `[i*3+2]`. Un array vuoto significa nessuna voce o una scheda/cella
# inaccessibile. Serial e il numero del livello non vengono restituiti qui.

SUB Main()
    # x/y/map seleziona la cella corrente.
    # La lunghezza dell'array è il numero di campi. Dividendo per 3 si ottiene il numero di record.

    # x/y/map seleziona la cella corrente.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = GetArrayLength(tiles) / 3
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- x/y/map seleziona la cella corrente.
- La lunghezza dell'array è il numero di campi. Dividendo per 3 si ottiene il numero di record.

### Itera su graphic e sull'altezza di tutti i record

```vb
# Itera su graphic e sull'altezza di tutti i record
#
# Legge le voci sopra il suolo in una cella della mappa corrente.
#
# Array è una sequenza piatta di Integer-triple `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Il numero di voci è uguale alla lunghezza dell'array /3. Per la voce i, graphic è in `[i*3]`,
# Z è in `[i*3+1]`, hue è in `[i*3+2]`. Un array vuoto significa nessuna voce o una scheda/cella
# inaccessibile. Serial e il numero del livello non vengono restituiti qui.

SUB Main()
    # offset è l'indice del primo campo della terna successiva, crescente di 3.
    # Il controllo offset+2 protegge la lettura dell'intero record.

    # offset è l'indice del primo campo della terna successiva, crescente di 3.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR offset = 0
    WHILE offset + 2 < GetArrayLength(tiles)
        UO.Print('Type: ' + CStr(tiles[offset]) + ', Z: ' + CStr(tiles[offset + 1]))
        offset = offset + 3
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- offset è l'indice del primo campo della terna successiva, crescente di 3.
- Il controllo offset+2 protegge la lettura dell'intero record.

### Leggi la prima voce hue

```vb
# Leggi la prima voce hue
#
# Legge le voci sopra il suolo in una cella della mappa corrente.
#
# Array è una sequenza piatta di Integer-triple `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Il numero di voci è uguale alla lunghezza dell'array /3. Per la voce i, graphic è in `[i*3]`,
# Z è in `[i*3+1]`, hue è in `[i*3+2]`. Un array vuoto significa nessuna voce o una scheda/cella
# inaccessibile. Serial e il numero del livello non vengono restituiti qui.

SUB Main()
    # x+1 seleziona una cella adiacente.
    # tiles[2] — colore del primo record; Questa non è la terza tessera.

    # x+1 seleziona una cella adiacente.
    VAR tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(tiles) >= 3 THEN
        VAR hue = tiles[2]
        UO.Print('First tile hue: ' + CStr(hue))
    ELSE
        UO.Print('No tile records')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- x+1 seleziona una cella adiacente.
- tiles[2] — colore del primo record; Questa non è la terza tessera.

---

[ru](API-UO-GetStaticTiles) · [en](API-UO-GetStaticTiles-en) · [uk](API-UO-GetStaticTiles-uk) · [de](API-UO-GetStaticTiles-de) · [fr](API-UO-GetStaticTiles-fr) · [it](API-UO-GetStaticTiles-it) · [es](API-UO-GetStaticTiles-es) · [zh-tw](API-UO-GetStaticTiles-zh-tw) · [ja](API-UO-GetStaticTiles-ja) · [ko](API-UO-GetStaticTiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

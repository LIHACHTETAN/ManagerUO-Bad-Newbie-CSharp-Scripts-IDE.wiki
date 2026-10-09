# UO.GetLandTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce il record catastale esteso della cella selezionata.

## Sintassi esatta

```text
UO.GetLandTileAt(x:Any, y:Any) -> Any
UO.GetLandTileAt(x:Any, y:Any, map:Any) -> Any
```

## Parametri

- `x` — X celle della mappa attualmente caricata; coordinate del mondo, non posizione all'interno del gump.
- `y` — Y celle della mappa attualmente caricata; coordinate del mondo, non posizione all'interno del gump.
- `map` — Numero della carta. Se questo argomento non è presente nel modulo selezionato, viene utilizzata la mappa corrente. Il vero client legge solo i riquadri dalla mappa attualmente caricata.

## Restituisce

Array dai campi 11 di un record; gli indici iniziano con 0:

- `[0] kind` - String: "land", "static" o "object".
- `[1] serial` - Integer: articolo dinamico serial; per land/static è uguale a 0.
- `[2] graphic` - Integer: grafica type.
- `[3] x`, `[4] y` - Integer: coordinate mondiali della cella.
- `[5] z` - Integer: altezza base mondiale.
- `[6] hue` - Integer: colore, vicino al suolo 0.
- `[7] flags` - Integer: bit flag 32 di ordine basso tiledata.
- `[8] name` - String: nome da tiledata.
- `[9] layer` - Integer: uno strato di equipaggiamento da tiledata, vicino al suolo 0; non un indice statico.
- `[10] height` - Integer: altezza di graphic da tiledata, vicino al suolo 0; non la coordinata Z.

Un array `[]` vuoto significa nessuna voce o una scheda/cella inaccessibile. Per GetStaticTileAt, index negativo/troppo grande dà anche `[]`; l'overflow dell'indice non seleziona la voce di qualcun altro.

## Comportamento

- I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio.
- Gli indici degli array iniziano con 0. Controlla GetArrayLength prima di leggere il campo. Z significa altezza nel mondo; layer è di proprietà dell'apparecchiatura tiledata e index è il numero di serie della voce della cella.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetLandTileAt

Restituisce il record catastale esteso della cella selezionata. I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio. Gli indici degli array iniziano con 0. Controlla GetArrayLength prima di leggere il campo. Z significa altezza nel mondo; layer è di proprietà dell'apparecchiatura di tiledata e index è il numero di serie della voce della cella.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)
            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetLandTileAt`.

#### 2. GetLandTileAt

Il metodo `GetLandTileAt` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetLandscapeTile`.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int world = NumberConversions.ToInt(map);
            int[] land = bridge.GetLandscapeTile(cellX, cellY, world) ?? Array.Empty<int>();
            return land.Length >= 2
                ? BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetLandTileAt`.

#### 3. GetLandscapeTile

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

Risultato del comando esterno: Array dai campi 11 di un record; gli indici iniziano con 0:

- `[0] kind` - String: "land", "static" o "object".
- `[1] serial` - Integer: articolo dinamico serial; per land/static è uguale a 0.
- `[2] graphic` - Integer: grafica type.
- `[3] x`, `[4] y` - Integer: coordinate mondiali della cella.
- `[5] z` - Integer: altezza base mondiale.
- `[6] hue` - Integer: colore, vicino al suolo 0.
- `[7] flags` - Integer: bit flag 32 di ordine basso tiledata.
- `[8] name` - String: nome da tiledata.
- `[9] layer` - Integer: uno strato di equipaggiamento da tiledata, vicino al suolo 0; non un indice statico.
- `[10] height` - Integer: altezza di graphic da tiledata, vicino al suolo 0; non la coordinata Z.

Un array `[]` vuoto significa nessuna voce o una scheda/cella inaccessibile. Per GetStaticTileAt, index negativo/troppo grande dà anche `[]`; l'overflow dell'indice non seleziona la voce di qualcun altro.


## Esempi

### Leggere type, Z e stratificare separatamente

```vb
# Leggere type, Z e stratificare separatamente
#
# Restituisce il record catastale esteso della cella selezionata.
#
# Array dai campi 11 di un record; gli indici iniziano con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: articolo dinamico serial; per land/static è uguale a 0.
# - `[2] graphic` - Integer: grafica type.
# - `[3] x`, `[4] y` - Integer: coordinate mondiali della cella.
# - `[5] z` - Integer: altezza base mondiale.
# - `[6] hue` - Integer: colore, vicino al suolo 0.
# - `[7] flags` - Integer: bit flag 32 di ordine basso tiledata.
# - `[8] name` - String: nome da tiledata.
# - `[9] layer` - Integer: uno strato di equipaggiamento da tiledata, vicino al suolo 0; non un
# indice statico.
# - `[10] height` - Integer: altezza di graphic da tiledata, vicino al suolo 0; non la
# coordinata Z.
#
# Un array `[]` vuoto significa nessuna voce o una scheda/cella inaccessibile. Per
# GetStaticTileAt, index negativo/troppo grande dà anche `[]`; l'overflow dell'indice non
# seleziona la voce di qualcun altro.

SUB Main()
    # x/y — posizione del carattere; la carta viene abbassata e selezionata automaticamente. Per
    # GetStaticTileAt, index=0 indica la prima voce.
    # I campi [2], [5], [9] hanno significati diversi; tutti vengono letti solo dopo aver
    # controllato la lunghezza di 11.

    # x/y — posizione del carattere; la carta viene abbassata e selezionata automaticamente. Per GetStaticTileAt, index=0 indica la prima voce.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print('Type: ' + CStr(tile[2]))
        UO.Print('World Z: ' + CStr(tile[5]))
        UO.Print('Equipment layer: ' + CStr(tile[9]))
    ELSE
        UO.Print('Tile is unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- x/y — posizione del carattere; la carta viene abbassata e selezionata automaticamente. Per GetStaticTileAt, index=0 indica la prima voce.
- I campi [2], [5], [9] hanno significati diversi; tutti vengono letti solo dopo aver controllato la lunghezza di 11.

### Ottieni nome e altezza graphic

```vb
# Ottieni nome e altezza graphic
#
# Restituisce il record catastale esteso della cella selezionata.
#
# Array dai campi 11 di un record; gli indici iniziano con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: articolo dinamico serial; per land/static è uguale a 0.
# - `[2] graphic` - Integer: grafica type.
# - `[3] x`, `[4] y` - Integer: coordinate mondiali della cella.
# - `[5] z` - Integer: altezza base mondiale.
# - `[6] hue` - Integer: colore, vicino al suolo 0.
# - `[7] flags` - Integer: bit flag 32 di ordine basso tiledata.
# - `[8] name` - String: nome da tiledata.
# - `[9] layer` - Integer: uno strato di equipaggiamento da tiledata, vicino al suolo 0; non un
# indice statico.
# - `[10] height` - Integer: altezza di graphic da tiledata, vicino al suolo 0; non la
# coordinata Z.
#
# Un array `[]` vuoto significa nessuna voce o una scheda/cella inaccessibile. Per
# GetStaticTileAt, index negativo/troppo grande dà anche `[]`; l'overflow dell'indice non
# seleziona la voce di qualcun altro.

SUB Main()
    # Vengono utilizzate le stesse coordinate; GetStaticTileAt legge index=0.
    # tile[8] è la stringa del nome, tile[10] è la dimensione dell'altezza da tiledata, non Z base.

    # Vengono utilizzate le stesse coordinate; GetStaticTileAt legge index=0.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print(tile[8])
        UO.Print('Graphic height: ' + CStr(tile[10]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Vengono utilizzate le stesse coordinate; GetStaticTileAt legge index=0.
- tile[8] è la stringa del nome, tile[10] è la dimensione dell'altezza da tiledata, non Z base.

### Preparare il bersaglio utilizzando type e le coordinate

```vb
# Preparare il bersaglio utilizzando type e le coordinate
#
# Restituisce il record catastale esteso della cella selezionata.
#
# Array dai campi 11 di un record; gli indici iniziano con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: articolo dinamico serial; per land/static è uguale a 0.
# - `[2] graphic` - Integer: grafica type.
# - `[3] x`, `[4] y` - Integer: coordinate mondiali della cella.
# - `[5] z` - Integer: altezza base mondiale.
# - `[6] hue` - Integer: colore, vicino al suolo 0.
# - `[7] flags` - Integer: bit flag 32 di ordine basso tiledata.
# - `[8] name` - String: nome da tiledata.
# - `[9] layer` - Integer: uno strato di equipaggiamento da tiledata, vicino al suolo 0; non un
# indice statico.
# - `[10] height` - Integer: altezza di graphic da tiledata, vicino al suolo 0; non la
# coordinata Z.
#
# Un array `[]` vuoto significa nessuna voce o una scheda/cella inaccessibile. Per
# GetStaticTileAt, index negativo/troppo grande dà anche `[]`; l'overflow dell'indice non
# seleziona la voce di qualcun altro.

SUB Main()
    # WaitTargetTile riceve graphic, x, y, z dai campi 2…5.
    # Questa è solo la preparazione per il prossimo target. L'esempio non attiva uno strumento o un
    # incantesimo. serial=0 per i dati statici non deve essere passato come ID dell'elemento.

    # WaitTargetTile riceve graphic, x, y, z dai campi 2…5.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- WaitTargetTile riceve graphic, x, y, z dai campi 2…5.
- Questa è solo la preparazione per il prossimo target. L'esempio non attiva uno strumento o un incantesimo. serial=0 per i dati statici non deve essere passato come ID dell'elemento.

---

[ru](API-UO-GetLandTileAt) · [en](API-UO-GetLandTileAt-en) · [uk](API-UO-GetLandTileAt-uk) · [de](API-UO-GetLandTileAt-de) · [fr](API-UO-GetLandTileAt-fr) · [it](API-UO-GetLandTileAt-it) · [es](API-UO-GetLandTileAt-es) · [zh-tw](API-UO-GetLandTileAt-zh-tw) · [ja](API-UO-GetLandTileAt-ja) · [ko](API-UO-GetLandTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

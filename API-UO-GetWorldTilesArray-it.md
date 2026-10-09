# UO.GetWorldTilesArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge i record estesi al suolo, i record fuori terra e gli oggetti del mondo caricati nell'area selezionata.

## Sintassi esatta

```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

## Parametri

- `minX` — Il primo bordo X del rettangolo, incluso; 0…65535.
- `minY` — Il primo bordo Y del rettangolo, incluso; 0…65535.
- `maxX` — Secondo bordo incluso X; il più piccolo/più grande dei due X viene selezionato automaticamente.
- `maxY` — Secondo bordo incluso Y; il più piccolo/più grande dei due Y viene selezionato automaticamente.
- `map` — Numero della carta. Se questo argomento non è presente nel modulo selezionato, viene utilizzata la mappa corrente. Il vero client legge solo i riquadri dalla mappa attualmente caricata.

## Restituisce

Record Array. Ciascun elemento result[i] ha il seguente formato:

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
- `[10] height` - Integer: altezza graphic da tiledata, vicino al suolo 0; non coordinare Z.

GetArrayLength(result) - il numero di record, non il numero di celle e non il numero di passaggi del percorso. Il risultato potrebbe essere vuoto. Uno x/y può avere più voci con diversi Z. La voce "object" ha serial; la voce "static" non ha uno serial adatto.

## Comportamento

- I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio.
- Gli indici degli array iniziano con 0. Controlla GetArrayLength prima di leggere il campo. Z significa altezza nel mondo; layer è di proprietà dell'apparecchiatura tiledata e index è il numero di serie della voce della cella.
- La parte statica utilizza GetStaticTiles: la sua selezione attuale include anche Multi/Item. Il mondo Item potrebbe inoltre essere presente come "object" con serial; Non trattare ogni voce come un elemento unico.
- GetWorldTilesArray limita la regione delle celle 1 000 000. Il superamento di coordinate esterne a 0...65535/map esterne a 0...255 causa un errore di comando anziché un array parziale. Per sondaggi frequenti, scegli una piccola area.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. GetWorldTilesArray

Legge i record estesi al suolo, i record fuori terra e gli oggetti del mondo caricati nell'area selezionata.

Moduli registrati:
```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio.

Frammento testato C#:
```csharp
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)
        {
            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int world = NumberConversions.ToInt(map);
            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue
                || world < 0 || world > byte.MaxValue)
                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");
            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)
                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");
            // Live world items have no per-result map field. Never combine the
            // current world's items with a request for a different map, or scan
            // every cell only to report the same unloaded-map failure repeatedly.
            if (world != bridge.WorldNumber)
                return new InjectionValue(Array.Empty<InjectionValue>());

            var result = new List<InjectionValue>();
            for (int cellX = firstX; cellX <= lastX; cellX++)
            for (int cellY = firstY; cellY <= lastY; cellY++)
            {
                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);
                if (cell.Kind == InjectionValueKind.Array)
                    result.AddRange(cell.Array);
            }

            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())
            {
                int objectX = bridge.GetX(serial);
                int objectY = bridge.GetY(serial);
                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)
                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,
                        bridge.GetZ(serial), bridge.GetColor(serial), 1));
            }
            return new InjectionValue(result.ToArray());
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetWorldTilesArray`.

#### 2. GetWorldItems

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Gli indici degli array iniziano con 0. Controlla GetArrayLength prima di leggere il campo. Z significa altezza nel mondo; layer è di proprietà dell'apparecchiatura di tiledata e index è il numero di serie della voce della cella.

Frammento testato C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetWorldItems`.

#### 3. GetX

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La parte statica utilizza GetStaticTiles: la sua selezione attuale include anche Multi/Item. Il mondo Item potrebbe inoltre essere presente come "object" con serial; Non trattare ogni voce come un elemento unico.

Frammento testato C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

#### 4. GetY

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

GetWorldTilesArray limita la regione delle celle 1 000 000. Il superamento di coordinate esterne a 0...65535/map esterne a 0...255 causa un errore di comando anziché un array parziale. Per sondaggi frequenti, scegli una piccola area.

Frammento testato C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

#### 5. GetGraphics

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

GetWorldTilesArray limita la regione delle celle 1 000 000. Il superamento di coordinate esterne a 0...65535/map esterne a 0...255 causa un errore di comando anziché un array parziale. Per sondaggi frequenti, scegli una piccola area.

Frammento testato C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGraphics`.

#### 6. GetZ

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

GetWorldTilesArray limita la regione delle celle 1 000 000. Il superamento di coordinate esterne a 0...65535/map esterne a 0...255 causa un errore di comando anziché un array parziale. Per sondaggi frequenti, scegli una piccola area.

Frammento testato C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetZ`.

#### 7. GetColor

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

GetWorldTilesArray limita la regione delle celle 1 000 000. Il superamento di coordinate esterne a 0...65535/map esterne a 0...255 causa un errore di comando anziché un array parziale. Per sondaggi frequenti, scegli una piccola area.

Frammento testato C#:
```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetColor`.

Record Array. Ciascun elemento result[i] ha il seguente formato:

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
- `[10] height` - Integer: altezza graphic da tiledata, vicino al suolo 0; non coordinare Z.

GetArrayLength(result) - il numero di record, non il numero di celle e non il numero di passaggi del percorso. Il risultato potrebbe essere vuoto. Uno x/y può avere più voci con diversi Z. La voce "object" ha serial; la voce "static" non ha uno serial adatto.


## Esempi

### Contare ed elencare i record

```vb
# Contare ed elencare i record
#
# Legge i record di terra estesi, i record di superficie e gli oggetti del mondo caricati
# zona selezionata.
#
# Record Array. Ciascun elemento di result[i] ha il seguente formato:
#
# Array dai campi 11 di un record; gli indici iniziano con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: articolo dinamico serial; per land/static è uguale a 0.
# - `[2] graphic` - Integer: grafica type.
# - `[3] x`, `[4] y` - Integer: coordinate mondiali della cella.
# - `[5] z` - Integer: altezza della base nel mondo.
# - `[6] hue` - Integer: colore, vicino al suolo 0.
# - `[7] flags` - Integer: bit 32 di ordine basso dei flag tiledata.
# - `[8] name` - String: nome da tiledata.
# - `[9] layer` - Integer: uno strato di equipaggiamento da tiledata, vicino al suolo 0; non un indice statico.
# - `[10] height` - Integer: altezza graphic da tiledata, vicino al suolo 0; non la coordinata Z.
#
# GetArrayLength(result) - il numero di record, non il numero di celle e non il numero di passaggi del percorso. Risultato
# potrebbe essere vuoto. Uno x/y può avere diversi record con diversi Z. Voce "object"
# ha serial; la voce "static" non ha uno serial adatto.

SUB Main()
    # GetWorldCell legge una cella; GetWorldTilesArray in questo esempio legge il quadrato 3×3 con
    # inclusi i confini.
    # cells[i] è un array annidato. tile[0] - categoria, [2] - graphic, [5] - Z.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        UO.Print(tile[0] + ': ' + CStr(tile[2]) + ', Z=' + CStr(tile[5]))
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetWorldCell legge una cella; GetWorldTilesArray in questo esempio legge il quadrato 3×3 con i bordi abilitati.
- cells[i] è un array annidato. tile[0] - categoria, [2] - graphic, [5] - Z.

### Mostra solo le voci con l'elemento serial

```vb
# Mostra solo le voci con l'elemento serial
#
# Legge i record di terra estesi, i record di superficie e gli oggetti del mondo caricati
# zona selezionata.
#
# Record Array. Ciascun elemento di result[i] ha il seguente formato:
#
# Array dai campi 11 di un record; gli indici iniziano con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: articolo dinamico serial; per land/static è uguale a 0.
# - `[2] graphic` - Integer: grafica type.
# - `[3] x`, `[4] y` - Integer: coordinate mondiali della cella.
# - `[5] z` - Integer: altezza della base nel mondo.
# - `[6] hue` - Integer: colore, vicino al suolo 0.
# - `[7] flags` - Integer: bit 32 di ordine basso dei flag tiledata.
# - `[8] name` - String: nome da tiledata.
# - `[9] layer` - Integer: uno strato di equipaggiamento da tiledata, vicino al suolo 0; non un indice statico.
# - `[10] height` - Integer: altezza graphic da tiledata, vicino al suolo 0; non la coordinata Z.
#
# GetArrayLength(result) - il numero di record, non il numero di celle e non il numero di passaggi del percorso. Risultato
# potrebbe essere vuoto. Uno x/y può avere diversi record con diversi Z. Voce "object"
# ha serial; la voce "static" non ha uno serial adatto.

SUB Main()
    # L'area viene selezionata in base alle coordinate, non al contenitore.
    # Il controllo di kind="object" separa gli articoli seriali da terra/statico; [1] contiene serial.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[0] = 'object' THEN
            UO.Print('Object serial: ' + CStr(tile[1]))
        END IF
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'area viene selezionata in base alle coordinate, non al contenitore.
- Il controllo di kind="object" separa gli articoli seriali da terra/statico; [1] contiene serial.

### Seleziona le voci all'altezza del carattere

```vb
# Seleziona le voci all'altezza del carattere
#
# Legge i record di terra estesi, i record di superficie e gli oggetti del mondo caricati
# zona selezionata.
#
# Record Array. Ciascun elemento di result[i] ha il seguente formato:
#
# Array dai campi 11 di un record; gli indici iniziano con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: articolo dinamico serial; per land/static è uguale a 0.
# - `[2] graphic` - Integer: grafica type.
# - `[3] x`, `[4] y` - Integer: coordinate mondiali della cella.
# - `[5] z` - Integer: altezza della base nel mondo.
# - `[6] hue` - Integer: colore, vicino al suolo 0.
# - `[7] flags` - Integer: bit 32 di ordine basso dei flag tiledata.
# - `[8] name` - String: nome da tiledata.
# - `[9] layer` - Integer: uno strato di equipaggiamento da tiledata, vicino al suolo 0; non un indice statico.
# - `[10] height` - Integer: altezza graphic da tiledata, vicino al suolo 0; non la coordinata Z.
#
# GetArrayLength(result) - il numero di record, non il numero di celle e non il numero di passaggi del percorso. Risultato
# potrebbe essere vuoto. Uno x/y può avere diversi record con diversi Z. Voce "object"
# ha serial; la voce "static" non ha uno serial adatto.

SUB Main()
    # tile[5] e GetZ() vengono confrontati nelle stesse unità di altezza mondiali.
    # L'uguaglianza Z filtra la base, ma non significa che l'intero pavimento sia percorribile o corrisponda.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[5] = UO.GetZ() THEN
            UO.Print(tile[8])
        END IF
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- tile[5] e GetZ() vengono confrontati nelle stesse unità di altezza mondiali.
- L'uguaglianza Z filtra la base, ma non significa che l'intero pavimento sia percorribile o corrisponda.

---

[ru](API-UO-GetWorldTilesArray) · [en](API-UO-GetWorldTilesArray-en) · [uk](API-UO-GetWorldTilesArray-uk) · [de](API-UO-GetWorldTilesArray-de) · [fr](API-UO-GetWorldTilesArray-fr) · [it](API-UO-GetWorldTilesArray-it) · [es](API-UO-GetWorldTilesArray-es) · [zh-tw](API-UO-GetWorldTilesArray-zh-tw) · [ja](API-UO-GetWorldTilesArray-ja) · [ko](API-UO-GetWorldTilesArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

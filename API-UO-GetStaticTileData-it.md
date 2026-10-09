# UO.GetStaticTileData

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la voce della guida estesa static graphic da tiledata.

## Sintassi esatta

```text
UO.GetStaticTileData(Tile:Any) -> Any
```

## Parametri

- `Tile` — Record Graphic/type, non serial e non un indice all'interno della cella. La tabella statica viene selezionata dal nome del comando stesso.

## Restituisce

Array dai campi 17 per graphic valido. Tutti i campi Integer, eccetto name (String):

- `[0] graphic` - Registrazioni graphic/type.
- `[1] flags`: bit di flag 32 di ordine basso.
- `[2] name` - nome da tiledata (String).
- `[3] weight` - peso da tiledata.
- `[4] layer`: numero del livello dell'apparecchiatura.
- `[5] count` è il campo Count di tiledata, non il numero di articoli nel mondo.
- Animazioni `[6] animId` - ID.
- `[7] hue` - hue da tiledata.
- `[8] lightIndex` — indice della sorgente luminosa.
- `[9] height` - altezza graphic, non altezza mondiale Z.
- `[10] wet` - 1 se è installato wet, altrimenti 0.
- `[11] impassable` - 1 se impassable, altrimenti 0.
- `[12] surface` - 1 se surface, altrimenti 0.
- `[13] foliage` - 1 se foliage, altrimenti 0.
- `[14] door` - 1 se door, altrimenti 0.
- `[15] wall` - 1 se wall, altrimenti 0.
- `[16] container` - 1 se container, altrimenti 0.

Per un graphic non valido, non sono presenti proprietà di riferimento: viene restituito l'array breve `[переданный graphic, 0, ""]`. Controlla l'intera lunghezza prima di leggere le proprietà. Questo non è Pascal record o un elenco di oggetti.

## Comportamento

- Il comando legge tiledata e non richiede un articolo con questo graphic nel mondo. I flag descrivono la risorsa; il risultato non sostituisce un controllo completo del percorso.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge la voce della guida estesa static graphic da tiledata. Il comando legge tiledata e non richiede un articolo con questo graphic nel mondo. I flag descrivono la risorsa; il risultato non sostituisce un controllo completo del percorso.

```csharp
case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. BuildTileData

Il metodo `BuildTileData` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `BuildTileData`.

#### 3. BuildTileData

Il metodo `BuildTileData` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `BuildTileData`.

#### 4. BuildTileData

Il metodo `BuildTileData` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetTileFlags`, `GetTileDataName`, `GetTileDataProperties`.

```csharp
private InjectionValue BuildTileData(int group, int tileId)
        {
            // Preserve the old [graphic, flags] indexes and append richer data.
            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].
            // Static: [graphic, flags, name, weight, layer, count, animId, hue,
            //          lightIndex, height, wet, impassable, surface, foliage,
            //          door, wall, container].
            var values = new List<InjectionValue>
            {
                new InjectionValue(tileId),
                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),
                new InjectionValue(bridge.GetTileDataName(group, tileId))
            };
            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));
            return new InjectionValue(values.ToArray());
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `BuildTileData`.

#### 5. GetTileFlags

Il metodo `GetTileFlags` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetTileFlags`.

#### 6. GetTileDataName

Il metodo `GetTileDataName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;
            return string.Empty;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetTileDataName`.

#### 7. GetTileDataProperties

Il metodo `GetTileDataProperties` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];
                return new[]
                {
                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,
                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,
                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0
                };
            }
            return Array.Empty<int>();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetTileDataProperties`.

Risultato del comando esterno: Array dai campi 17 per graphic valido. Tutti i campi Integer, eccetto name (String):

- `[0] graphic` - Registrazioni graphic/type.
- `[1] flags`: bit di flag 32 di ordine basso.
- `[2] name` - nome da tiledata (String).
- `[3] weight` - peso da tiledata.
- `[4] layer`: numero del livello dell'apparecchiatura.
- `[5] count` è il campo Count di tiledata, non il numero di articoli nel mondo.
- Animazioni `[6] animId` - ID.
- `[7] hue` - hue da tiledata.
- `[8] lightIndex` — indice della sorgente luminosa.
- `[9] height` - altezza graphic, non altezza mondiale Z.
- `[10] wet` - 1 se è installato wet, altrimenti 0.
- `[11] impassable` - 1 se impassable, altrimenti 0.
- `[12] surface` - 1 se surface, altrimenti 0.
- `[13] foliage` - 1 se foliage, altrimenti 0.
- `[14] door` - 1 se door, altrimenti 0.
- `[15] wall` - 1 se wall, altrimenti 0.
- `[16] container` - 1 se container, altrimenti 0.

Per un graphic non valido, non sono presenti proprietà di riferimento: viene restituito l'array breve `[переданный graphic, 0, ""]`. Controlla l'intera lunghezza prima di leggere le proprietà. Questo non è Pascal record o un elenco di oggetti.


## Esempi

### Leggi il nome della voce

```vb
# Leggi il nome della voce
#
# Legge la voce della guida estesa static graphic da tiledata.
#
# Array dai campi 17 per graphic valido. Tutti i campi Integer, eccetto name (String):
#
# - `[0] graphic` - Registrazioni graphic/type.
# - `[1] flags`: bit di flag 32 di ordine basso.
# - `[2] name` - nome da tiledata (String).
# - `[3] weight` - peso da tiledata.
# - `[4] layer`: numero del livello dell'apparecchiatura.
# - `[5] count` è il campo Count di tiledata, non il numero di articoli nel mondo.
# - Animazioni `[6] animId` - ID.
# - `[7] hue` - hue da tiledata.
# - `[8] lightIndex` — indice della sorgente luminosa.
# - `[9] height` - altezza graphic, non altezza mondiale Z.
# - `[10] wet` - 1 se è installato wet, altrimenti 0.
# - `[11] impassable` - 1 se impassable, altrimenti 0.
# - `[12] surface` - 1 se surface, altrimenti 0.
# - `[13] foliage` - 1 se foliage, altrimenti 0.
# - `[14] door` - 1 se door, altrimenti 0.
# - `[15] wall` - 1 se wall, altrimenti 0.
# - `[16] container` - 1 se container, altrimenti 0.
#
# Per un graphic non valido, non sono presenti proprietà di riferimento: viene restituito
# l'array breve `[переданный graphic, 0, ""]`. Controlla l'intera lunghezza prima di leggere le
# proprietà. Questo non è Pascal record o un elenco di oggetti.

SUB Main()
    # Tile — numerico graphic della tabella selezionata.
    # data[2] contiene il nome. Il controllo della lunghezza separa una voce completa da una voce
    # breve di un graphic non valido.

    # Tile — numerico graphic della tabella selezionata.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print(data[2])
    ELSE
        UO.Print('Tiledata entry is unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Tile — numerico graphic della tabella selezionata.
- data[2] contiene il nome. Il controllo della lunghezza separa una voce completa da una voce breve di un graphic non valido.

### Controlla il flag booleano individuale

```vb
# Controlla il flag booleano individuale
#
# Legge la voce della guida estesa static graphic da tiledata.
#
# Array dai campi 17 per graphic valido. Tutti i campi Integer, eccetto name (String):
#
# - `[0] graphic` - Registrazioni graphic/type.
# - `[1] flags`: bit di flag 32 di ordine basso.
# - `[2] name` - nome da tiledata (String).
# - `[3] weight` - peso da tiledata.
# - `[4] layer`: numero del livello dell'apparecchiatura.
# - `[5] count` è il campo Count di tiledata, non il numero di articoli nel mondo.
# - Animazioni `[6] animId` - ID.
# - `[7] hue` - hue da tiledata.
# - `[8] lightIndex` — indice della sorgente luminosa.
# - `[9] height` - altezza graphic, non altezza mondiale Z.
# - `[10] wet` - 1 se è installato wet, altrimenti 0.
# - `[11] impassable` - 1 se impassable, altrimenti 0.
# - `[12] surface` - 1 se surface, altrimenti 0.
# - `[13] foliage` - 1 se foliage, altrimenti 0.
# - `[14] door` - 1 se door, altrimenti 0.
# - `[15] wall` - 1 se wall, altrimenti 0.
# - `[16] container` - 1 se container, altrimenti 0.
#
# Per un graphic non valido, non sono presenti proprietà di riferimento: viene restituito
# l'array breve `[переданный graphic, 0, ""]`. Controlla l'intera lunghezza prima di leggere le
# proprietà. Questo non è Pascal record o un elenco di oggetti.

SUB Main()
    # data[11] - campo separato impassable: 1=true, 0=false.
    # Questo controllo non tiene conto degli altri oggetti nella cella o delle abilità del
    # personaggio.

    # data[11] - campo separato impassable: 1=true, 0=false.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        IF data[11] THEN
            UO.Print('Impassable flag is set')
        ELSE
            UO.Print('Impassable flag is not set')
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- data[11] - campo separato impassable: 1=true, 0=false.
- Questo controllo non tiene conto degli altri oggetti nella cella o delle abilità del personaggio.

### Stampa graphic e la maschera della bandiera generale

```vb
# Stampa graphic e la maschera della bandiera generale
#
# Legge la voce della guida estesa static graphic da tiledata.
#
# Array dai campi 17 per graphic valido. Tutti i campi Integer, eccetto name (String):
#
# - `[0] graphic` - Registrazioni graphic/type.
# - `[1] flags`: bit di flag 32 di ordine basso.
# - `[2] name` - nome da tiledata (String).
# - `[3] weight` - peso da tiledata.
# - `[4] layer`: numero del livello dell'apparecchiatura.
# - `[5] count` è il campo Count di tiledata, non il numero di articoli nel mondo.
# - Animazioni `[6] animId` - ID.
# - `[7] hue` - hue da tiledata.
# - `[8] lightIndex` — indice della sorgente luminosa.
# - `[9] height` - altezza graphic, non altezza mondiale Z.
# - `[10] wet` - 1 se è installato wet, altrimenti 0.
# - `[11] impassable` - 1 se impassable, altrimenti 0.
# - `[12] surface` - 1 se surface, altrimenti 0.
# - `[13] foliage` - 1 se foliage, altrimenti 0.
# - `[14] door` - 1 se door, altrimenti 0.
# - `[15] wall` - 1 se wall, altrimenti 0.
# - `[16] container` - 1 se container, altrimenti 0.
#
# Per un graphic non valido, non sono presenti proprietà di riferimento: viene restituito
# l'array breve `[переданный graphic, 0, ""]`. Controlla l'intera lunghezza prima di leggere le
# proprietà. Questo non è Pascal record o un elenco di oggetti.

SUB Main()
    # data[0] ripete lo graphic trasmesso, data[1] è una maschera di flag generale.
    # La maschera può contenere più bit contemporaneamente; il suo valore numerico non è serial.

    # data[0] ripete lo graphic trasmesso, data[1] è una maschera di flag generale.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print('Graphic: ' + CStr(data[0]))
        UO.Print('Flags: ' + CStr(data[1]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- data[0] ripete lo graphic trasmesso, data[1] è una maschera di flag generale.
- La maschera può contenere più bit contemporaneamente; il suo valore numerico non è serial.

---

[ru](API-UO-GetStaticTileData) · [en](API-UO-GetStaticTileData-en) · [uk](API-UO-GetStaticTileData-uk) · [de](API-UO-GetStaticTileData-de) · [fr](API-UO-GetStaticTileData-fr) · [it](API-UO-GetStaticTileData-it) · [es](API-UO-GetStaticTileData-es) · [zh-tw](API-UO-GetStaticTileData-zh-tw) · [ja](API-UO-GetStaticTileData-ja) · [ko](API-UO-GetStaticTileData-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

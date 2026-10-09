# UO.GetTileHeight

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l'altezza di graphic dalla voce tiledata.

## Sintassi esatta

```text
UO.GetTileHeight(group:Any, tileId:Any) -> Integer
```

## Parametri

- `group` — 0 - tavolato terrestre (land); 1 - tabella di graphic statici. L'implementazione considera qualsiasi group diverso da zero come una seconda tabella; utilizzare 0 o 1.
- `tileId` — Graphic/type registra in tiledata, solitamente l'intero 0…65535. Questo non è lo serial di un oggetto o un indice statico all'interno di una cella.

## Restituisce

Integer - altezza grafica in unità Z da tiledata. Questa è la dimensione dell'altezza del grafico, non la coordinata mondiale della sua base Z. Per terra, voce mancante o altitudine zero, viene restituito 0. L'altezza di per sé non dimostra la capacità di attraversare il paese.

## Comportamento

- Questo comando legge la voce di riferimento graphic; le coordinate del mondo non sono necessarie. group=0 e group=1 selezionano tabelle diverse anche se tileId è la stessa.
- La proprietà viene letta dai dati graphic e non dallo stato corrente di un particolare articolo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetTileHeight

Legge l'altezza di graphic dalla voce tiledata. In questa fase vengono chiamati `GetTileDataProperties`. Questo comando legge la voce di riferimento graphic; le coordinate del mondo non sono necessarie. group=0 e group=1 selezionano tabelle diverse anche se tileId è la stessa. La proprietà viene letta dai dati graphic e non dallo stato corrente di un particolare articolo.

```csharp
public int GetTileHeight(InjectionValue group, InjectionValue tileId)
        {
            int tileGroup = NumberConversions.ToInt(group);
            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();
            return tileGroup == 0 || properties.Length < 7 ? 0 : properties[6];
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetTileHeight`.

#### 2. GetTileDataProperties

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

Risultato del comando esterno: Integer - altezza grafica in unità Z da tiledata. Questa è la dimensione dell'altezza del grafico, non la coordinata mondiale della sua base Z. Per terra, voce mancante o altitudine zero, viene restituito 0. L'altezza di per sé non dimostra la capacità di attraversare il paese.


## Esempi

### Leggi le proprietà del famoso static graphic

```vb
# Leggi le proprietà del famoso static graphic
#
# Legge l'altezza di graphic dalla voce tiledata.
#
# Integer - altezza grafica in unità Z da tiledata. Questa è la dimensione dell'altezza del
# grafico, non la coordinata mondiale della sua base Z. Per terra, voce mancante o altitudine
# zero, viene restituito 0. L'altezza di per sé non dimostra la capacità di attraversare il
# paese.

SUB Main()
    # group=1 seleziona static tiledata; tileId=0x0CCA - graphic albero.
    # value contiene il risultato descritto nella sezione Resi; il suo significato non coincide con
    # serial.

    # group=1 seleziona static tiledata; tileId=0x0CCA - graphic albero.
    VAR value = UO.GetTileHeight(1, 0x0CCA)
    UO.Print('Tiledata height: ' + CStr(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- group=1 seleziona static tiledata; tileId=0x0CCA - graphic albero.
- value contiene il risultato descritto nella sezione Resi; il suo significato non coincide con serial.

### Leggi la proprietà graphic dell'oggetto trovato

```vb
# Leggi la proprietà graphic dell'oggetto trovato
#
# Legge l'altezza di graphic dalla voce tiledata.
#
# Integer - altezza grafica in unità Z da tiledata. Questa è la dimensione dell'altezza del
# grafico, non la coordinata mondiale della sua base Z. Per terra, voce mancante o altitudine
# zero, viene restituito 0. L'altezza di per sé non dimostra la capacità di attraversare il
# paese.

SUB Main()
    # FindType restituisce serial. GetType lo trasforma nel numerico graphic.
    # group=1 viene utilizzato per gli articoli; in tileId viene trasmesso graphic, non item.

    # FindType restituisce serial. GetType lo trasforma nel numerico graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileHeight(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FindType restituisce serial. GetType lo trasforma nel numerico graphic.
- group=1 viene utilizzato per gli articoli; in tileId viene trasmesso graphic, non item.

### Leggi la proprietà del terreno sotto il carattere

```vb
# Leggi la proprietà del terreno sotto il carattere
#
# Legge l'altezza di graphic dalla voce tiledata.
#
# Integer - altezza grafica in unità Z da tiledata. Questa è la dimensione dell'altezza del
# grafico, non la coordinata mondiale della sua base Z. Per terra, voce mancante o altitudine
# zero, viene restituito 0. L'altezza di per sé non dimostra la capacità di attraversare il
# paese.

SUB Main()
    # I primi due argomenti GetLandscapeTile sono il mondo attuale X/Y; la terza è la mappa attuale.
    # land[0] contiene terre graphic. group=0 sceglie land tiledata. Per GetTileLayer/GetTileHeight
    # il terreno dà 0.

    # I primi due argomenti GetLandscapeTile sono il mondo attuale X/Y; la terza è la mappa attuale.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileHeight(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- I primi due argomenti GetLandscapeTile sono il mondo attuale X/Y; la terza è la mappa attuale.
- land[0] contiene terre graphic. group=0 sceglie land tiledata. Per GetTileLayer/GetTileHeight il terreno dà 0.

---

[ru](API-UO-GetTileHeight) · [en](API-UO-GetTileHeight-en) · [uk](API-UO-GetTileHeight-uk) · [de](API-UO-GetTileHeight-de) · [fr](API-UO-GetTileHeight-fr) · [it](API-UO-GetTileHeight-it) · [es](API-UO-GetTileHeight-es) · [zh-tw](API-UO-GetTileHeight-zh-tw) · [ja](API-UO-GetTileHeight-ja) · [ko](API-UO-GetTileHeight-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

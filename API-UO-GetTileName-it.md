# UO.GetTileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il nome graphic dalla voce tiledata.

## Sintassi esatta

```text
UO.GetTileName(group:Any, tileId:Any) -> String
```

## Parametri

- `group` — 0 - tavolato terrestre (land); 1 - tabella di graphic statici. L'implementazione considera qualsiasi group diverso da zero come una seconda tabella; utilizzare 0 o 1.
- `tileId` — Graphic/type registra in tiledata, solitamente l'intero 0…65535. Questo non è lo serial di un oggetto o un indice statico all'interno di una cella.

## Restituisce

String - nome dai file di gioco tiledata. Una stringa vuota indica un nome vuoto o uno tileId non valido. Il nome è preso dalle risorse del gioco e non viene tradotto automaticamente nella lingua dell'interfaccia IDE. Questo non è il nome di un elemento specifico dal server.

## Comportamento

- Questo comando legge la voce di riferimento graphic; le coordinate del mondo non sono necessarie. group=0 e group=1 selezionano tabelle diverse anche se tileId è la stessa.
- La proprietà viene letta dai dati graphic e non dallo stato corrente di un particolare articolo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetTileName

Legge il nome graphic dalla voce tiledata. In questa fase vengono chiamati `GetTileDataName`. Questo comando legge la voce di riferimento graphic; le coordinate del mondo non sono necessarie. group=0 e group=1 selezionano tabelle diverse anche se tileId è la stessa. La proprietà viene letta dai dati graphic e non dallo stato corrente di un particolare articolo.

```csharp
public string GetTileName(InjectionValue group, InjectionValue tileId)
            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetTileName`.

#### 2. GetTileDataName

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

Risultato del comando esterno: String - nome dai file di gioco tiledata. Una stringa vuota indica un nome vuoto o uno tileId non valido. Il nome è preso dalle risorse del gioco e non viene tradotto automaticamente nella lingua dell'interfaccia IDE. Questo non è il nome di un elemento specifico dal server.


## Esempi

### Leggi le proprietà del famoso static graphic

```vb
# Leggi le proprietà del famoso static graphic
#
# Legge il nome graphic dalla voce tiledata.
#
# String - nome dai file di gioco tiledata. Una stringa vuota indica un nome vuoto o uno tileId
# non valido. Il nome è preso dalle risorse del gioco e non viene tradotto automaticamente nella
# lingua dell'interfaccia IDE. Questo non è il nome di un elemento specifico dal server.

SUB Main()
    # group=1 seleziona static tiledata; tileId=0x0CCA - graphic albero.
    # value contiene il risultato descritto nella sezione Resi; il suo significato non coincide con
    # serial.

    # group=1 seleziona static tiledata; tileId=0x0CCA - graphic albero.
    VAR value = UO.GetTileName(1, 0x0CCA)
    IF value <> '' THEN
        UO.Print(value)
    ELSE
        UO.Print('No tiledata name')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- group=1 seleziona static tiledata; tileId=0x0CCA - graphic albero.
- value contiene il risultato descritto nella sezione Resi; il suo significato non coincide con serial.

### Leggi la proprietà graphic dell'oggetto trovato

```vb
# Leggi la proprietà graphic dell'oggetto trovato
#
# Legge il nome graphic dalla voce tiledata.
#
# String - nome dai file di gioco tiledata. Una stringa vuota indica un nome vuoto o uno tileId
# non valido. Il nome è preso dalle risorse del gioco e non viene tradotto automaticamente nella
# lingua dell'interfaccia IDE. Questo non è il nome di un elemento specifico dal server.

SUB Main()
    # FindType restituisce serial. GetType lo trasforma nel numerico graphic.
    # group=1 viene utilizzato per gli articoli; in tileId viene trasmesso graphic, non item.

    # FindType restituisce serial. GetType lo trasforma nel numerico graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileName(1, graphic)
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
# Legge il nome graphic dalla voce tiledata.
#
# String - nome dai file di gioco tiledata. Una stringa vuota indica un nome vuoto o uno tileId
# non valido. Il nome è preso dalle risorse del gioco e non viene tradotto automaticamente nella
# lingua dell'interfaccia IDE. Questo non è il nome di un elemento specifico dal server.

SUB Main()
    # I primi due argomenti GetLandscapeTile sono il mondo attuale X/Y; la terza è la mappa attuale.
    # land[0] contiene terre graphic. group=0 sceglie land tiledata. Per GetTileLayer/GetTileHeight
    # il terreno dà 0.

    # I primi due argomenti GetLandscapeTile sono il mondo attuale X/Y; la terza è la mappa attuale.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileName(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- I primi due argomenti GetLandscapeTile sono il mondo attuale X/Y; la terza è la mappa attuale.
- land[0] contiene terre graphic. group=0 sceglie land tiledata. Per GetTileLayer/GetTileHeight il terreno dà 0.

---

[ru](API-UO-GetTileName) · [en](API-UO-GetTileName-en) · [uk](API-UO-GetTileName-uk) · [de](API-UO-GetTileName-de) · [fr](API-UO-GetTileName-fr) · [it](API-UO-GetTileName-it) · [es](API-UO-GetTileName-es) · [zh-tw](API-UO-GetTileName-zh-tw) · [ja](API-UO-GetTileName-ja) · [ko](API-UO-GetTileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

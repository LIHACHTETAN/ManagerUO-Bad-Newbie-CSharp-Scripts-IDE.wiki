# UO.GetTileFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la maschera di bit della proprietà graphic dalla voce tiledata.

## Sintassi esatta

```text
UO.GetTileFlags(group:Any, tileId:Any) -> Any
```

## Parametri

- `group` — 0 - tavolato terrestre (land); 1 - tabella di graphic statici. L'implementazione considera qualsiasi group diverso da zero come una seconda tabella; utilizzare 0 o 1.
- `tileId` — Graphic/type registra in tiledata, solitamente l'intero 0…65535. Questo non è lo serial di un oggetto o un indice statico all'interno di una cella.

## Restituisce

Integer: bit 32 di ordine basso dei flag tiledata. Il set di bit più significativo risulta in un numero con segno negativo. 0 significa l'assenza di questi flag o tileId non valido; Questo non è un segno indipendente di errore e non Boolean. È possibile impostare più proprietà contemporaneamente.

## Comportamento

- Questo comando legge la voce di riferimento graphic; le coordinate del mondo non sono necessarie. group=0 e group=1 selezionano tabelle diverse anche se tileId è la stessa.
- La proprietà viene letta dai dati graphic e non dallo stato corrente di un particolare articolo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetTileFlags

Legge la maschera di bit della proprietà graphic dalla voce tiledata. In questa fase vengono chiamati `GetTileFlags`. Questo comando legge la voce di riferimento graphic; le coordinate del mondo non sono necessarie. group=0 e group=1 selezionano tabelle diverse anche se tileId è la stessa. La proprietà viene letta dai dati graphic e non dallo stato corrente di un particolare articolo.

```csharp
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)
            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetTileFlags`.

#### 2. GetTileFlags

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

Risultato del comando esterno: Integer - bit 32 di ordine inferiore dei flag tiledata. Il set di bit più significativo risulta in un numero con segno negativo. 0 significa l'assenza di questi flag o tileId non valido; Questo non è un segno indipendente di errore e non Boolean. È possibile impostare più proprietà contemporaneamente.


## Esempi

### Leggi le proprietà del famoso static graphic

```vb
# Leggi le proprietà del famoso static graphic
#
# Legge la maschera di bit della proprietà graphic dalla voce tiledata.
#
# Integer: bit 32 di ordine basso dei flag tiledata. Il set di bit più significativo risulta in
# un numero con segno negativo. 0 significa l'assenza di questi flag o tileId non valido; Questo
# non è un segno indipendente di errore e non Boolean. È possibile impostare più proprietà
# contemporaneamente.

SUB Main()
    # group=1 seleziona static tiledata; tileId=0x0CCA - graphic albero.
    # value contiene il risultato descritto nella sezione Resi; il suo significato non coincide con
    # serial.

    # group=1 seleziona static tiledata; tileId=0x0CCA - graphic albero.
    VAR value = UO.GetTileFlags(1, 0x0CCA)
    IF contains(value, 0x40) THEN
        UO.Print('Impassable flag is set')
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
# Legge la maschera di bit della proprietà graphic dalla voce tiledata.
#
# Integer: bit 32 di ordine basso dei flag tiledata. Il set di bit più significativo risulta in
# un numero con segno negativo. 0 significa l'assenza di questi flag o tileId non valido; Questo
# non è un segno indipendente di errore e non Boolean. È possibile impostare più proprietà
# contemporaneamente.

SUB Main()
    # FindType restituisce serial. GetType lo trasforma nel numerico graphic.
    # group=1 viene utilizzato per gli articoli; in tileId viene trasmesso graphic, non item.

    # FindType restituisce serial. GetType lo trasforma nel numerico graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileFlags(1, graphic)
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
# Legge la maschera di bit della proprietà graphic dalla voce tiledata.
#
# Integer: bit 32 di ordine basso dei flag tiledata. Il set di bit più significativo risulta in
# un numero con segno negativo. 0 significa l'assenza di questi flag o tileId non valido; Questo
# non è un segno indipendente di errore e non Boolean. È possibile impostare più proprietà
# contemporaneamente.

SUB Main()
    # I primi due argomenti GetLandscapeTile sono il mondo attuale X/Y; la terza è la mappa attuale.
    # land[0] contiene terre graphic. group=0 sceglie land tiledata. Per GetTileLayer/GetTileHeight
    # il terreno dà 0.

    # I primi due argomenti GetLandscapeTile sono il mondo attuale X/Y; la terza è la mappa attuale.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileFlags(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- I primi due argomenti GetLandscapeTile sono il mondo attuale X/Y; la terza è la mappa attuale.
- land[0] contiene terre graphic. group=0 sceglie land tiledata. Per GetTileLayer/GetTileHeight il terreno dà 0.

---

[ru](API-UO-GetTileFlags) · [en](API-UO-GetTileFlags-en) · [uk](API-UO-GetTileFlags-uk) · [de](API-UO-GetTileFlags-de) · [fr](API-UO-GetTileFlags-fr) · [it](API-UO-GetTileFlags-it) · [es](API-UO-GetTileFlags-es) · [zh-tw](API-UO-GetTileFlags-zh-tw) · [ja](API-UO-GetTileFlags-ja) · [ko](API-UO-GetTileFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

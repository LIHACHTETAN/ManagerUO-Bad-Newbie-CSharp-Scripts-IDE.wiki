# UO.GetLayerCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Conta i record di geometria non terrestre in una cella.

## Sintassi esatta

```text
UO.GetLayerCount(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parametri

- `X` — Coordinata mondiale X della cella della mappa corrente, non la posizione nel gump.
- `Y` — Coordinata mondiale Y della cella della mappa corrente.
- `WorldNum` — Numero di carta/sfaccettatura; utilizzare UO.WorldNum(). Viene letta solo la carta attualmente caricata.

## Restituisce

Integer — il numero di triplette graphic/Z/hue ricevute da GetStaticTiles. Nel client attuale vengono presi in considerazione Static, Multi e Item: più record della stessa altezza vengono conteggiati separatamente. Una casella vuota/un'altra carta dà 0. Questo non è il numero del livello dell'attrezzatura, non il numero di piani, non il numero di altezze uniche e non Boolean.

## Comportamento

- Il comando legge la mappa locale e non attiva il movimento o target. Una cella fuori dalla dimensione della mappa non viene sostituita da una cella in una colonna adiacente.
- L'altezza di Z, graphic/type, il colore di hue, le bandiere e il livello dell'attrezzatura hanno significati diversi. Null graphic o Z=0 possono essere dati validi; controlla il modulo dei risultati.
- La composizione corrisponde a ReadStaticsXY, non a GetLayer o ObjAtLayer. Questo client include articoli e parti dinamici Multi; Il libro di consultazione originale Stealth descrive il contatore statico.

### Funzioni interne: dalla chiamata al risultato

Questa è una catena di metodi client C# reali. I nomi dei metodi interni non sono comandi UO aggiuntivi. Il codice da eseguire e tutte le procedure di supporto sono mostrate di seguito.

#### 1. ExecuteClientApiCompatibility

La diramazione GetLayerCount passa da X/Y/WorldNum a GetStaticTiles.

Divide la lunghezza del bemolle int[] per 3 e restituisce Integer.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Ottiene X/Y/map sul thread del gioco, quindi scorre l'elenco degli oggetti cella fino a Map.GetTile.

Restituisce le triple piatte graphic/Z/hue per Static, Multi e Item. Questa è un'estensione del client attuale: il campione include parti di case caricate e oggetti a terra, ma non Land e non Mobile. Una mancata corrispondenza della mappa genera un array vuoto.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticTiles`.

#### 3. GetChunk2

Ottiene X/Y del blocco mappa e il flag load. Controlla entrambi gli assi prima di calcolare l'indice lineare; coordinate negative e troppo grandi danno null.

Restituisce lo Chunk o null caricato/riutilizzato. Quando load=true può leggere un blocco dalle risorse; la lettura a freddo non ha una garanzia temporale rigorosa.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lettura non sposta il personaggio né invia comandi al server. La geometria cambia tra le richieste; l'array risultante è il risultato di questa lettura e non una sottoscrizione alle modifiche.


## Esempi

### Contare i record in base al carattere

```vb
# Contare i record in base al carattere
#
# Conta i record di geometria non terrestre in una cella.
#
# Integer — il numero di triplette graphic/Z/hue ricevute da GetStaticTiles. Nel client attuale
# vengono presi in considerazione Static, Multi e Item: più record della stessa altezza vengono
# conteggiati separatamente. Una casella vuota/un'altra carta dà 0. Questo non è il numero del
# livello dell'attrezzatura, non il numero di piani, non il numero di altezze uniche e non
# Boolean.

SUB Main()
    # count: numero di record di cella; 1 significa un ingresso, non un successo logico.

    # count: numero di record di cella; 1 significa un ingresso, non un successo logico.
    VAR count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- count: numero di record di cella; 1 significa un ingresso, non un successo logico.

### Leggi le terzine e conta da un'immagine

```vb
# Leggi le terzine e conta da un'immagine
#
# Conta i record di geometria non terrestre in una cella.
#
# Integer — il numero di triplette graphic/Z/hue ricevute da GetStaticTiles. Nel client attuale
# vengono presi in considerazione Static, Multi e Item: più record della stessa altezza vengono
# conteggiati separatamente. Una casella vuota/un'altra carta dà 0. Questo non è il numero del
# livello dell'attrezzatura, non il numero di piani, non il numero di altezze uniche e non
# Boolean.

SUB Main()
    # ReadStaticsXY restituisce un Array bemolle: graphic, Z, hue, poi i tre successivi.
    # Dividendo la lunghezza per 3 si contano i record di uno snapshot. Uno GetLayerCount separato
    # potrebbe successivamente fornire un numero diverso se il mondo fosse cambiato.

    # ReadStaticsXY restituisce un Array bemolle: graphic, Z, hue, poi i tre successivi.
    VAR tiles = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = CInt(GetArrayLength(tiles) / 3)
    UO.Print('Records in this snapshot: ' + CStr(count))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ReadStaticsXY restituisce un Array bemolle: graphic, Z, hue, poi i tre successivi.
- Dividendo la lunghezza per 3 si contano i record di uno snapshot. Uno GetLayerCount separato potrebbe successivamente fornire un numero diverso se il mondo fosse cambiato.

### Controlla la cella adiacente

```vb
# Controlla la cella adiacente
#
# Conta i record di geometria non terrestre in una cella.
#
# Integer — il numero di triplette graphic/Z/hue ricevute da GetStaticTiles. Nel client attuale
# vengono presi in considerazione Static, Multi e Item: più record della stessa altezza vengono
# conteggiati separatamente. Una casella vuota/un'altra carta dà 0. Questo non è il numero del
# livello dell'attrezzatura, non il numero di piani, non il numero di altezze uniche e non
# Boolean.

SUB Main()
    # L'assenza di registrazioni non prova il passaggio di terra. Anche la presenza di una
    # registrazione non prova che si tratti di un muro.

    # L'assenza di registrazioni non prova il passaggio di terra. Anche la presenza di una registrazione non prova che si tratti di un muro.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR count = UO.GetLayerCount(x, y, UO.WorldNum())
    IF count > 0 THEN
        UO.Print('Non-land geometry exists: ' + CStr(count))
    ELSE
        UO.Print('No loaded non-land records')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'assenza di registrazioni non prova il passaggio di terra. Anche la presenza di una registrazione non prova che si tratti di un muro.

---

[ru](API-UO-GetLayerCount) · [en](API-UO-GetLayerCount-en) · [uk](API-UO-GetLayerCount-uk) · [de](API-UO-GetLayerCount-de) · [fr](API-UO-GetLayerCount-fr) · [it](API-UO-GetLayerCount-it) · [es](API-UO-GetLayerCount-es) · [zh-tw](API-UO-GetLayerCount-zh-tw) · [ja](API-UO-GetLayerCount-ja) · [ko](API-UO-GetLayerCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

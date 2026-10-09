# UO.GetMapCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge graphic, altezza e bandiere del terreno in una cella della mappa.

## Sintassi esatta

```text
UO.GetMapCell(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parametri

- `X` — Coordinata mondiale X della cella della mappa corrente, non la posizione nel gump.
- `Y` — Coordinata mondiale Y della cella della mappa corrente.
- `WorldNum` — Numero di carta/sfaccettatura; utilizzare UO.WorldNum(). Viene letta solo la carta attualmente caricata.

## Restituisce

Array di tre Integer: [0] graphic/type atterra, [1] basi mondiali Z land, [2] bit flag minori 32 tiledata. Una cella inaccessibile o un'altra carta dà uno Array vuoto. Questo non è serial, Boolean o Pascal record; non utilizzare i campi .Tile/.Z. Per il numero di campi, chiamare GetArrayLength(cell).

## Comportamento

- Il comando legge la mappa locale e non attiva il movimento o target. Una cella fuori dalla dimensione della mappa non viene sostituita da una cella in una colonna adiacente.
- L'altezza di Z, graphic/type, il colore di hue, le bandiere e il livello dell'attrezzatura hanno significati diversi. Null graphic o Z=0 possono essere dati validi; controlla il modulo dei risultati.

### Funzioni interne: dalla chiamata al risultato

Questa è una catena di metodi client C# reali. I nomi dei metodi interni non sono comandi UO aggiuntivi. Il codice da eseguire e tutte le procedure di supporto sono mostrate di seguito.

#### 1. ExecuteClientApiCompatibility

Il ramo GetMapCell accetta tre argomenti X/Y/WorldNum e li converte in Integer.

Copia int[] dai valori di script bridge.GetLandscapeTile a Array, preservando l'ordine di tutti e tre i campi.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLandscapeTile

Riceve X/Y/carta tramite Invoke nello streaming del gioco. Se la mappa non corrisponde, restituisce un int[] vuoto; altrimenti cerca Land nell'elenco delle celle.

Restituisce [graphic, Z, flags32] o un array vuoto. Z è la base di land, flags32 è lo 32 di ordine basso del bit tiledata. GetSurfaceZ legge AverageZ separatamente.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLandscapeTile`.

#### 3. GetChunk2

Ottiene X/Y del blocco mappa e il flag load. Controlla entrambi gli assi prima di calcolare l'indice lineare; coordinate negative e troppo grandi danno null.

Restituisce lo Chunk o null caricato/riutilizzato. Quando load=true può leggere un blocco dalle risorse; la lettura a freddo non ha una garanzia temporale rigorosa.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lettura non sposta il personaggio né invia comandi al server. La geometria cambia tra le richieste; l'array risultante è il risultato di questa lettura e non una sottoscrizione alle modifiche.


## Esempi

### Leggi il terreno sotto il personaggio

```vb
# Leggi il terreno sotto il personaggio
#
# Legge graphic, altezza e bandiere del terreno in una cella della mappa.
#
# Array di tre Integer: [0] graphic/type atterra, [1] basi mondiali Z land, [2] bit flag minori
# 32 tiledata. Una cella inaccessibile o un'altra carta dà uno Array vuoto. Questo non è serial,
# Boolean o Pascal record; non utilizzare i campi .Tile/.Z. Per il numero di campi, chiamare
# GetArrayLength(cell).

SUB Main()
    # X/Y sono presi da self, WorldNum è la carta corrente. cell salva tutti i campi di una
    # chiamata.
    # Gli indici iniziano con 0. cell[1] è un'altezza, non un segno di una ricerca riuscita; un
    # array vuoto viene controllato prima dell'indicizzazione.

    # X/Y sono presi da self, WorldNum è la carta corrente. cell salva tutti i campi di una chiamata.
    VAR cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Type: ' + CStr(cell[0]))
        UO.Print('Land Z: ' + CStr(cell[1]))
        UO.Print('Flags: ' + CStr(cell[2]))
    ELSE
        UO.Print('Map cell unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- X/Y sono presi da self, WorldNum è la carta corrente. cell salva tutti i campi di una chiamata.
- Gli indici iniziano con 0. cell[1] è un'altezza, non un segno di una ricerca riuscita; un array vuoto viene controllato prima dell'indicizzazione.

### Confronta due celle adiacenti

```vb
# Confronta due celle adiacenti
#
# Legge graphic, altezza e bandiere del terreno in una cella della mappa.
#
# Array di tre Integer: [0] graphic/type atterra, [1] basi mondiali Z land, [2] bit flag minori
# 32 tiledata. Una cella inaccessibile o un'altra carta dà uno Array vuoto. Questo non è serial,
# Boolean o Pascal record; non utilizzare i campi .Tile/.Z. Per il numero di campi, chiamare
# GetArrayLength(cell).

SUB Main()
    # La seconda chiamata legge la casella ad est, entrambi utilizzando la stessa carta.
    # La differenza di altezza dal suolo non dimostra la percorribilità: muri, statica e altri
    # oggetti vengono controllati separatamente.

    # La seconda chiamata legge la casella ad est, entrambi utilizzando la stessa carta.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR here = UO.GetMapCell(x, y, map)
    VAR east = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(here) = 3 AND GetArrayLength(east) = 3 THEN
        UO.Print('Land difference: ' + CStr(east[1] - here[1]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La seconda chiamata legge la casella ad est, entrambi utilizzando la stessa carta.
- La differenza di altezza dal suolo non dimostra la percorribilità: muri, statica e altri oggetti vengono controllati separatamente.

### Confronta la base della terra con la superficie media

```vb
# Confronta la base della terra con la superficie media
#
# Legge graphic, altezza e bandiere del terreno in una cella della mappa.
#
# Array di tre Integer: [0] graphic/type atterra, [1] basi mondiali Z land, [2] bit flag minori
# 32 tiledata. Una cella inaccessibile o un'altra carta dà uno Array vuoto. Questo non è serial,
# Boolean o Pascal record; non utilizzare i campi .Tile/.Z. Per il numero di campi, chiamare
# GetArrayLength(cell).

SUB Main()
    # GetMapCell legge Land.Z; GetSurfaceZ legge Land.AverageZ.
    # Entrambi i valori sono l'altezza. Su terreni in pendenza possono variare; Questa non è
    # l'altezza del pavimento della casa.

    # GetMapCell legge Land.Z; GetSurfaceZ legge Land.AverageZ.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        VAR average = UO.GetSurfaceZ(x, y, map)
        UO.Print('Base: ' + CStr(cell[1]) + ', average: ' + CStr(average))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetMapCell legge Land.Z; GetSurfaceZ legge Land.AverageZ.
- Entrambi i valori sono l'altezza. Su terreni in pendenza possono variare; Questa non è l'altezza del pavimento della casa.

---

[ru](API-UO-GetMapCell) · [en](API-UO-GetMapCell-en) · [uk](API-UO-GetMapCell-uk) · [de](API-UO-GetMapCell-de) · [fr](API-UO-GetMapCell-fr) · [it](API-UO-GetMapCell-it) · [es](API-UO-GetMapCell-es) · [zh-tw](API-UO-GetMapCell-zh-tw) · [ja](API-UO-GetMapCell-ja) · [ko](API-UO-GetMapCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

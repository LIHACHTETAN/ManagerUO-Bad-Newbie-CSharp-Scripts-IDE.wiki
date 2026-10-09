# UO.GetSurfaceZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l'altezza media della superficie del terreno in una cella.

## Sintassi esatta

```text
UO.GetSurfaceZ(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parametri

- `X` — Coordinata mondiale X della cella della mappa corrente, non la posizione nel gump.
- `Y` — Coordinata mondiale Y della cella della mappa corrente.
- `WorldNum` — Numero di carta/sfaccettatura; utilizzare UO.WorldNum(). Viene letta solo la carta attualmente caricata.

## Restituisce

Integer - Land.AverageZ, inclusa altezza negativa e 0. Se non è presente alcuna corrispondenza mappa/terreno o mappa, viene restituito 0, quindi questo valore non distingue i dati mancanti dall'altezza reale di 0. Questo non è Boolean, il pavimento o l'altezza dell'elemento statico più vicino.

## Comportamento

- Il comando legge la mappa locale e non attiva il movimento o target. Una cella fuori dalla dimensione della mappa non viene sostituita da una cella in una colonna adiacente.
- L'altezza di Z, graphic/type, il colore di hue, le bandiere e il livello dell'attrezzatura hanno significati diversi. Null graphic o Z=0 possono essere dati validi; controlla il modulo dei risultati.

### Funzioni interne: dalla chiamata al risultato

Questa è una catena di metodi client C# reali. I nomi dei metodi interni non sono comandi UO aggiuntivi. Il codice da eseguire e tutte le procedure di supporto sono mostrate di seguito.

#### 1. ExecuteClientApiCompatibility

La filiale GetSurfaceZ accetta X/Y/WorldNum.

Restituisce Integer dal metodo bridge con lo stesso nome.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetSurfaceZ

Trasferisce la lettura allo streaming del gioco, controlla la carta corrente e cerca Land tramite Map.GetTile.

Restituisce AverageZ della prima terra; quando i dati 0 non sono disponibili. Le altezze Item/Multi/Static non vengono selezionate qui.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetSurfaceZ`.

#### 3. GetChunk2

Ottiene X/Y del blocco mappa e il flag load. Controlla entrambi gli assi prima di calcolare l'indice lineare; coordinate negative e troppo grandi danno null.

Restituisce lo Chunk o null caricato/riutilizzato. Quando load=true può leggere un blocco dalle risorse; la lettura a freddo non ha una garanzia temporale rigorosa.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lettura non sposta il personaggio né invia comandi al server. La geometria cambia tra le richieste; l'array risultante è il risultato di questa lettura e non una sottoscrizione alle modifiche.


## Esempi

### Altezza media sotto il personaggio

```vb
# Altezza media sotto il personaggio
#
# Legge l'altezza media della superficie del terreno in una cella.
#
# Integer - Land.AverageZ, inclusa altezza negativa e 0. Se non è presente alcuna corrispondenza
# mappa/terreno o mappa, viene restituito 0, quindi questo valore non distingue i dati mancanti
# dall'altezza reale di 0. Questo non è Boolean, il pavimento o l'altezza dell'elemento statico
# più vicino.

SUB Main()
    # Tutti e tre i parametri si riferiscono alla cella corrente della mappa. z è un'altezza
    # numerica, non il risultato del movimento.

    # Tutti e tre i parametri si riferiscono alla cella corrente della mappa. z è un'altezza numerica, non il risultato del movimento.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR z = UO.GetSurfaceZ(x, y, map)
    UO.Print('Average land Z: ' + CStr(z))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Tutti e tre i parametri si riferiscono alla cella corrente della mappa. z è un'altezza numerica, non il risultato del movimento.

### Controlla la disponibilità del terreno prima di leggere

```vb
# Controlla la disponibilità del terreno prima di leggere
#
# Legge l'altezza media della superficie del terreno in una cella.
#
# Integer - Land.AverageZ, inclusa altezza negativa e 0. Se non è presente alcuna corrispondenza
# mappa/terreno o mappa, viene restituito 0, quindi questo valore non distingue i dati mancanti
# dall'altezza reale di 0. Questo non è Boolean, il pavimento o l'altezza dell'elemento statico
# più vicino.

SUB Main()
    # GetMapCell è necessario per distinguere i dati mancanti dall'altezza di 0. La mappa potrebbe
    # ancora cambiare tra due chiamate.

    # GetMapCell è necessario per distinguere i dati mancanti dall'altezza di 0. La mappa potrebbe ancora cambiare tra due chiamate.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Average: ' + CStr(UO.GetSurfaceZ(x, y, map)))
    ELSE
        UO.Print('No land data')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetMapCell è necessario per distinguere i dati mancanti dall'altezza di 0. La mappa potrebbe ancora cambiare tra due chiamate.

### Mostra il cambiamento dell'altezza media verso est

```vb
# Mostra il cambiamento dell'altezza media verso est
#
# Legge l'altezza media della superficie del terreno in una cella.
#
# Integer - Land.AverageZ, inclusa altezza negativa e 0. Se non è presente alcuna corrispondenza
# mappa/terreno o mappa, viene restituito 0, quindi questo valore non distingue i dati mancanti
# dall'altezza reale di 0. Questo non è Boolean, il pavimento o l'altezza dell'elemento statico
# più vicino.

SUB Main()
    # La differenza mostra la pendenza della terra. Questo esempio non sposta nulla e non calcola il
    # percorso.

    # La differenza mostra la pendenza della terra. Questo esempio non sposta nulla e non calcola il percorso.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR a = UO.GetMapCell(x, y, map)
    VAR b = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(a) = 3 AND GetArrayLength(b) = 3 THEN
        VAR difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map)
        UO.Print('Average difference: ' + CStr(difference))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La differenza mostra la pendenza della terra. Questo esempio non sposta nulla e non calcola il percorso.

---

[ru](API-UO-GetSurfaceZ) · [en](API-UO-GetSurfaceZ-en) · [uk](API-UO-GetSurfaceZ-uk) · [de](API-UO-GetSurfaceZ-de) · [fr](API-UO-GetSurfaceZ-fr) · [it](API-UO-GetSurfaceZ-it) · [es](API-UO-GetSurfaceZ-es) · [zh-tw](API-UO-GetSurfaceZ-zh-tw) · [ja](API-UO-GetSurfaceZ-ja) · [ko](API-UO-GetSurfaceZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

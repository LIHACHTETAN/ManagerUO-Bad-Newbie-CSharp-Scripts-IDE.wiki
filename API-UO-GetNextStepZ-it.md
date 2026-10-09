# UO.GetNextStepZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Calcola l'altezza stimata del passo successivo nella direzione specificata.

## Sintassi esatta

```text
UO.GetNextStepZ(CurrX:Any, CurrY:Any, DestX:Any, DestY:Any, WorldNum:Any, CurrZ:Any) -> Integer
```

## Parametri

- `CurrX` — Mondo iniziale X, solitamente UO.GetX().
- `CurrY` — Mondo iniziale Y, solitamente UO.GetY().
- `DestX` — Destinazione X. Per controllare un passaggio specifico, supera una cella adiacente.
- `DestY` — destinazione Y; insieme a DestX specifica la direzione di un passo, anziché un percorso completo.
- `WorldNum` — Numero di carta/sfaccettatura; utilizzare UO.WorldNum(). Viene letta solo la carta attualmente caricata.
- `CurrZ` — Altezza iniziale Z, solitamente UO.GetZ(); il calcolo geometrico utilizza l'intervallo -128..127.

## Restituisce

Integer: Z calcolato per il passaggio successivo; 0 e i numeri negativi sono altezze valide. Quando un personaggio o un'altra carta 0 è disabilitata. Il metodo restituisce il componente di controllo Z anche se non passabile; il numero in sé non è una conferma del passaggio. Per bandiera e altezza insieme utilizzare IsWorldCellPassable e leggere [0]/[1].

## Comportamento

- Il comando legge la mappa locale e non attiva il movimento o target. Una cella fuori dalla dimensione della mappa non viene sostituita da una cella in una colonna adiacente.
- L'altezza di Z, graphic/type, il colore di hue, le bandiere e il livello dell'attrezzatura hanno significati diversi. Null graphic o Z=0 possono essere dati validi; controlla il modulo dei risultati.
- Il calcolo non fa un passo e non apre la porta. Controlla la geometria locale; il servitore può rifiutare il movimento effettivo. Se bridge non restituisce Z, viene utilizzato CurrZ.

### Funzioni interne: dalla chiamata al risultato

Questa è una catena di metodi client C# reali. I nomi dei metodi interni non sono comandi UO aggiuntivi. Il codice da eseguire e tutte le procedure di supporto sono mostrate di seguito.

#### 1. ExecuteClientApiCompatibility

Il ramo GetNextStepZ analizza sei argomenti; se non c'è connessione o un'altra carta restituisce 0.

Trasferimenti da CurrX/CurrY/CurrZ/DestX/DestY/WorldNum a CheckWorldStep. Seleziona [1], non [0]; se il risultato è breve, restituisce CurrZ.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CheckWorldStep

Nel flusso di gioco, controlla la mappa/Pathfinder, determina la direzione in base ai segni della differenza di coordinate e limita lo Z originale all'intervallo sbyte.

CanWalkForQuery calcola la cella vicina e Z; restituisce [passable, z]. Carta mancante/Pathfinder dà [0,CurrZ], corrispondente a X/Y - [1,CurrZ].

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CheckWorldStep`.

#### 3. CanWalkForQuery

Verifica una singola transizione rispetto alle regole della geometria locale senza eseguire un percorso automatico.

Restituisce la passabilità e modifica X/Y/Z per riferimento. Il controllo non eredita il filtro del percorso dello script attivo di qualcun altro.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalkForQuery`.

#### 4. GetChunk2

Ottiene X/Y del blocco mappa e il flag load. Controlla entrambi gli assi prima di calcolare l'indice lineare; coordinate negative e troppo grandi danno null.

Restituisce lo Chunk o null caricato/riutilizzato. Quando load=true può leggere un blocco dalle risorse; la lettura a freddo non ha una garanzia temporale rigorosa.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

La lettura non sposta il personaggio né invia comandi al server. La geometria cambia tra le richieste; l'array risultante è il risultato di questa lettura e non una sottoscrizione alle modifiche.


## Esempi

### Scopri l'altezza stimata del gradino orientale

```vb
# Scopri l'altezza stimata del gradino orientale
#
# Calcola l'altezza stimata del passo successivo nella direzione specificata.
#
# Integer: Z calcolato per il passaggio successivo; 0 e i numeri negativi sono altezze valide.
# Quando un personaggio o un'altra carta 0 è disabilitata. Il metodo restituisce il componente
# di controllo Z anche se non passabile; il numero in sé non è una conferma del passaggio. Per
# bandiera e altezza insieme utilizzare IsWorldCellPassable e leggere [0]/[1].

SUB Main()
    # Sei parametri: X/Y originale, X/Y vicino, mappa e Z originale. nextZ - altezza, non
    # TRUE/FALSE.

    # Sei parametri: X/Y originale, X/Y vicino, mappa e Z originale. nextZ - altezza, non TRUE/FALSE.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z)
    UO.Print('Candidate Z: ' + CStr(nextZ))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sei parametri: X/Y originale, X/Y vicino, mappa e Z originale. nextZ - altezza, non TRUE/FALSE.

### Metti insieme la bandiera del terreno e l'altitudine

```vb
# Metti insieme la bandiera del terreno e l'altitudine
#
# Calcola l'altezza stimata del passo successivo nella direzione specificata.
#
# Integer: Z calcolato per il passaggio successivo; 0 e i numeri negativi sono altezze valide.
# Quando un personaggio o un'altra carta 0 è disabilitata. Il metodo restituisce il componente
# di controllo Z anche se non passabile; il numero in sé non è una conferma del passaggio. Per
# bandiera e altezza insieme utilizzare IsWorldCellPassable e leggere [0]/[1].

SUB Main()
    # IsWorldCellPassable ha un ordine diverso di sette argomenti:
    # CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
    # Logico 1/0 - solo stepResult[0]. stepResult[1] e il risultato GetNextStepZ rimangono
    # l'altezza.

    # IsWorldCellPassable ha un ordine diverso di sette argomenti: CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR stepResult = UO.IsWorldCellPassable(x, y, z, x + 1, y, z, UO.WorldNum())
    IF GetArrayLength(stepResult) = 2 THEN
        IF stepResult[0] = TRUE THEN
            UO.Print('Passable, Z: ' + CStr(stepResult[1]))
        ELSE
            UO.Print('Blocked')
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- IsWorldCellPassable ha un ordine diverso di sette argomenti: CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
- Logico 1/0 - solo stepResult[0]. stepResult[1] e il risultato GetNextStepZ rimangono l'altezza.

### Spegnimento separato dall'altitudine reale 0

```vb
# Spegnimento separato dall'altitudine reale 0
#
# Calcola l'altezza stimata del passo successivo nella direzione specificata.
#
# Integer: Z calcolato per il passaggio successivo; 0 e i numeri negativi sono altezze valide.
# Quando un personaggio o un'altra carta 0 è disabilitata. Il metodo restituisce il componente
# di controllo Z anche se non passabile; il numero in sé non è una conferma del passaggio. Per
# bandiera e altezza insieme utilizzare IsWorldCellPassable e leggere [0]/[1].

SUB Main()
    # La chiamata viene effettuata solo quando esiste una connessione nota. Tra il controllo e la
    # lettura la connessione potrebbe perdersi; Z=0 non è ancora un codice di successo.

    # La chiamata viene effettuata solo quando esiste una connessione nota. Tra il controllo e la lettura la connessione potrebbe perdersi; Z=0 non è ancora un codice di successo.
    IF UO.Connected() = TRUE THEN
        VAR x = UO.GetX()
        VAR y = UO.GetY()
        VAR z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ())
        UO.Print('South candidate Z: ' + CStr(z))
    ELSE
        UO.Print('Character disconnected')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La chiamata viene effettuata solo quando esiste una connessione nota. Tra il controllo e la lettura la connessione potrebbe perdersi; Z=0 non è ancora un codice di successo.

---

[ru](API-UO-GetNextStepZ) · [en](API-UO-GetNextStepZ-en) · [uk](API-UO-GetNextStepZ-uk) · [de](API-UO-GetNextStepZ-de) · [fr](API-UO-GetNextStepZ-fr) · [it](API-UO-GetNextStepZ-it) · [es](API-UO-GetNextStepZ-es) · [zh-tw](API-UO-GetNextStepZ-zh-tw) · [ja](API-UO-GetNextStepZ-ja) · [ko](API-UO-GetNextStepZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

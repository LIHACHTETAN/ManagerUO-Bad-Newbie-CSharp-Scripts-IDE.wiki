# UO.MoveItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trasferisce tutti gli oggetti idonei direttamente da un contenitore all'altro o a terra. Gli elementi vengono selezionati da graphic e hue; ogni stack viene trasferito interamente. Si tratta di trasportare oggetti, non del personaggio che cammina e non dell'inclusione interattiva di MassMove.

## Sintassi esatta

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```

## Parametri

- `Container` — Serial del contenitore originale, come backpack, "backpack", nome AddObject o hex-ID. Il contenuto deve essere già scaricato. 0 non è una fonte valida; ground non seleziona le cose attorno al personaggio. Per uno zaino, specificare backpack, non self.
- `ItemsType` — Graphic di un articolo, ad esempio 0x0EED - oro. Non le cose ID e non il corpo di mobile. Numero negativo o 0xFFFF - tutti i tipi. La maschera array/tipo non è accettata.
- `ItemsColor` — Cose Hue. -1 (o un altro numero negativo) e 0xFFFF - qualsiasi; 0 - solo hue 0. Non serial e non notoriety.
- `MoveIntoID` — Serial del contenitore di destinazione o dell'alias dell'oggetto. Per il tuo zaino - backpack. Per i terreni: il numero 0 (anche ground/"ground"/UO.Ground()). La fonte e la destinazione devono essere diverse. -1 non è l'abbreviazione di backpack in questo comando. Self - serial mobile, e non sostituisce automaticamente il suo zaino.
- `X` — Se il contenitore è diverso da zero, la posizione è ALL'INTERNO del suo gump; -1,-1 lasciano il posizionamento al server. A terra, le coordinate mondiali sono 0..65535, entrambe obbligatorie e non negative. Non i pixel dello schermo del mondo di gioco e non il punto finale del percorso.
- `Y` — Se il contenitore è diverso da zero, la posizione è ALL'INTERNO del suo gump; -1,-1 lasciano il posizionamento al server. A terra, le coordinate mondiali sono 0..65535, entrambe obbligatorie e non negative. Non i pixel dello schermo del mondo di gioco e non il punto finale del percorso.
- `Z` — L'altezza del mondo quando steso a terra; utilizzare l'altitudine effettiva del sito (intervallo di protocollo -128..127). Nell'esempio del contenitore è indicato 0. Questo non è un indice del livello dell'attrezzatura.
- `DelayMS` — Ritardo tra le richieste accettate in millisecondi. In realtà, max(GrabDelay, max(0, DelayMS)); c'è anche un'attesa dopo l'ultimo trasferimento inviato. 350 non significa articoli 350 e non garantisce la conferma entro 350 ms.

## Restituisce

La registrazione Any restituisce effettivamente Integer 1/TRUE se viene accettata almeno una richiesta di trasferimento, altrimenti 0/FALSE. Questo non è un numero di elementi o una garanzia che TUTTE le corrispondenze verranno trasferite. Controlla il contenuto dopo che il server ha risposto. Una cancellazione di emergenza interrompe la procedura e non è necessaria per restituire FALSE.

## Comportamento

- Sono richiesti tutti gli otto argomenti. Un elenco di figli diretti del contenitore originale viene creato una volta; Non esiste attraversamento ricorsivo. Una volta inclusa nell'elenco, la borsa viene spostata come un unico articolo insieme al suo contenuto, anziché essere disimballata.
- Prende l'intero stack attuale di ogni partita. Il limite al numero di articoli o unità non viene impostato da questo comando; per tali scenari vedere [UO.MassMove](API-UO-MassMove-it). Ignore non viene utilizzato come filtro aggiuntivo per questo campione.
- Prima di ogni azione, ricontrolla che l'articolo sia ancora nel suo contenitore originale. Il divieto di annidare un contenitore in se stesso/discendente e l'indisponibilità dell'articolo potrebbero comportare un salto. Una coda non è una transazione: le azioni già inviate non vengono ripristinate.
- Se source=0, source/destination identico o massa con X/Y negativo restituisce 0 e segnala un errore. Il server determina la risoluzione, la portata, la capacità e il risultato finale. Non eseguire contemporaneamente altre operazioni con gli oggetti sollevati.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Nel ramo, MoveItems converte otto argomenti e chiama bridge.MoveItems.

Lo script stesso non costruisce un percorso e non cammina.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveContainerItems

Seleziona il contenuto diretto tramite type/hue; per ogni articolo disponibile, richiede un bonifico e tollera un ritardo.

Conta gli elementi selezionati e inviati; verso l'esterno MoveItems restituisce solo Sent > 0 come 1/0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveContainerItems`.

#### 3. TryMoveItemRequest

Controlla l'oggetto/l'incarico, prende l'intero stack e invia DropItem.

Le coordinate dipendono dal fatto che il contenitore sia serial o ground=0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TryMoveItemRequest`.

Gli esempi specificano i contenitori esistenti e le coordinate esplicite; il contenuto finale è confermato dagli aggiornamenti del server.


## Esempi

### Raccogli l'oro dal forziere selezionato e mettilo nel tuo zaino

```vb
SUB Main()
    # Apri in anticipo il baule originale e selezionalo target.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse source = backpack OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    # source, gold type, any hue, backpack, auto X/Y, Z, delay ms.
    VAR sent = UO.MoveItems(source, 0x0EED, -1, backpack, -1, -1, 0, 350)
    IF sent = FALSE THEN
        UO.Print("No gold transfer request was accepted")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0EED - type oro; Da -1 a ItemsColor - qualsiasi hue. -1,-1 dopo backpack è una posizione automatica nel gump, non a terra. 350 ms - il ritardo minimo desiderato, tenendo conto di GrabDelay. Tutte le pile d'oro diritte vengono prese intere.

### Posiziona le bende nella posizione specificata del gumpa toracico

```vb
SUB Main()
    # Apri il baule di destinazione e selezionalo target prima di iniziare.
    VAR destination = ASC(UO.GetSerial("lasttarget"), 0)
    IF destination = 0 OrElse destination = backpack OrElse NOT UO.Exists(destination) THEN
        RETURN
    END IF
    # 30,40 - coordinate ALL'INTERNO della finestra destination.
    VAR sent = UO.MoveItems(backpack, 0x0E21, -1, destination, 30, 40, 0, 350)
    IF sent <> 0 THEN
        UO.Print("Transfer requested; verify the destination contents")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0E21 - bende, non il corpo umano. backpack - fonte, destination - serial petto. Tutte le corrispondenze vengono inviate a un punto 30,40; il server può unire gli stack o modificare la posizione.

### Posiziona tutte le pile diritte dello type selezionato una accanto all'altra sul terreno

```vb
FUNCTION DropTypeBesideMe(itemType)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    # 0 - terra. X/Y/Z sono le coordinate del mondo, non il gump.
    RETURN UO.MoveItems(backpack, itemType, -1, 0, x, y, z, 350)
END FUNCTION

SUB Main()
    # L'esempio illustra l'oro. Prima di iniziare controlla la cella libera X+1/Y.
    IF NOT DropTypeBesideMe(0x0EED) THEN
        UO.Print("No ground drop request was accepted")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- itemType specifica il tipo, non la quantità; tutte le sue pile diritte vengono trasportate in uno zaino. X+1/Y/Z è un esempio di punto adiacente alla stessa altezza: per una pendenza/muro selezionare la coordinata corretta. Per la modalità mondiale è richiesta l'assegnazione 0. TRUE parla solo della richiesta accettata, non dello zaino rilasciato.

---

[ru](API-UO-MoveItems) · [en](API-UO-MoveItems-en) · [uk](API-UO-MoveItems-uk) · [de](API-UO-MoveItems-de) · [fr](API-UO-MoveItems-fr) · [it](API-UO-MoveItems-it) · [es](API-UO-MoveItems-es) · [zh-tw](API-UO-MoveItems-zh-tw) · [ja](API-UO-MoveItems-ja) · [ko](API-UO-MoveItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

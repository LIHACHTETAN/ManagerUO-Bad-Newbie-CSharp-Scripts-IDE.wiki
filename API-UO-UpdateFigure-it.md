# UO.UpdateFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Sostituisce la descrizione di una figura esistente sulla mappa locale.

## Sintassi esatta

```text
UO.UpdateFigure(FigureID:Any, figure:Any) -> Any
```

## Parametri

- `FigureID` — Da Integer da ID a state.MapFigures, risultante da AddFigure. ID sconosciuto dà 0.
- `figure` — Array o una stringa con |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Minimo primi campi numerici 9; worldNum è la carta corrente per impostazione predefinita, text è vuota per impostazione predefinita.
- `figure[0] (kind)` — kind deve essere 0..4, coord 0..1 e FigureID positivo. WorldMapGump.SetYokoMapFigure restituisce 0 al di fuori di questi limiti.
- `figure[1] (coord)` — kind deve essere 0..4, coord 0..1 e FigureID positivo. WorldMapGump.SetYokoMapFigure restituisce 0 al di fuori di questi limiti.

## Restituisce

Integer Boolean: 1 - l'analisi ha avuto esito positivo e bridge.SetMapFigure ha restituito un risultato diverso da zero, dopodiché il record è stato aggiornato; 0 - nessun ID, errore nel campo di testo struttura/numerico o bridge non riuscito.

## Comportamento

- TryMapFigureArg accetta Array o |String. Vengono convertiti i primi campi 9; il testo numerico viene controllato da TryStr2Int. Vista/notazione breve non supportata: 0, altri errori di conversione della vista potrebbero interrompere lo script.
- Se bridge fallisce, il record runtime esistente non viene sostituito. In caso di successo, SerializeMapFigure viene salvato con i campi numerici e il testo 10. La figura è solo locale, non un elemento del server.
- kind: 0 linea, 1 ellisse (32 segmenti del contorno), 2 contorno rettangolare, 3 freccia, 4 testo. coord=0 trasforma le coordinate del mondo sulla mappa; coord=1 usa pixel relativi all’area di disegno. x1/y1 e x2/y2 sono estremi/limiti; per una freccia del mondo x2=y2=0 usa Player come inizio e x1/y1 come destinazione. color è 0x00BBGGRR (byte basso rosso) per i contorni. brushColor/brushStyle sono memorizzati ma non usati nel rendering: nessun riempimento. worldNum<0 mostra su ogni mappa, altrimenti solo su quella indicata. Il testo usa il carattere della mappa al primo punto (+3 pixel nelle altre forme), non il colore del contorno.
- WorldMapGump conserva i disegni in un dizionario statico del processo. Script/chat/macro dello stesso mondo/profilo condividono GetPersistentState e il contatore ID; processi Manager distinti non condividono disegni. World.Clear/YokoScripts.Clear e il caricamento del profilo non cancellano né ripristinano il dizionario (solo UserStatics viene ripristinato). I disegni possono sopravvivere a un cambio mondo/profilo nello stesso processo, secondo worldNum; un nuovo stato può riutilizzare un ID esistente. ClearFigures cancella esplicitamente disegni e dati dello stato corrente. Il successo indica dati salvati/eliminati, non la visualizzazione.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Sostituisce la descrizione di una figura esistente sulla mappa locale.

TryMapFigureArg accetta Array o |String. Vengono convertiti i primi campi 9; il testo numerico viene controllato da TryStr2Int. Vista/notazione breve non supportata: 0, altri errori di conversione della vista potrebbero interrompere lo script.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. TryMapFigureArg

TryMapFigureArg accetta Array o |String. Vengono convertiti i primi campi 9; il testo numerico viene controllato da TryStr2Int. Vista/notazione breve non supportata: 0, altri errori di conversione della vista potrebbero interrompere lo script.

Se bridge fallisce, il record runtime esistente non viene sostituito. In caso di successo, SerializeMapFigure viene salvato con i campi numerici e il testo 10. La figura è solo locale, non un elemento del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TryMapFigureArg`.

#### 3. SetMapFigure

Se bridge fallisce, il record runtime esistente non viene sostituito. In caso di successo, SerializeMapFigure viene salvato con i campi numerici e il testo 10. La figura è solo locale, non un elemento del server.

Integer Boolean: 1 - l'analisi ha avuto esito positivo e bridge.SetMapFigure ha restituito un risultato diverso da zero, dopodiché il record è stato aggiornato; 0 - nessun ID, errore nel campo di testo struttura/numerico o bridge non riuscito.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetMapFigure`.

#### 4. DrawYokoMapFigures

kind: 0 linea, 1 ellisse (32 segmenti del contorno), 2 contorno rettangolare, 3 freccia, 4 testo. coord=0 trasforma le coordinate del mondo sulla mappa; coord=1 usa pixel relativi all’area di disegno. x1/y1 e x2/y2 sono estremi/limiti; per una freccia del mondo x2=y2=0 usa Player come inizio e x1/y1 come destinazione. color è 0x00BBGGRR (byte basso rosso) per i contorni. brushColor/brushStyle sono memorizzati ma non usati nel rendering: nessun riempimento. worldNum<0 mostra su ogni mappa, altrimenti solo su quella indicata. Il testo usa il carattere della mappa al primo punto (+3 pixel nelle altre forme), non il colore del contorno.

kind: 0 linea, 1 ellisse (32 segmenti del contorno), 2 contorno rettangolare, 3 freccia, 4 testo. coord=0 trasforma le coordinate del mondo sulla mappa; coord=1 usa pixel relativi all’area di disegno. x1/y1 e x2/y2 sono estremi/limiti; per una freccia del mondo x2=y2=0 usa Player come inizio e x1/y1 come destinazione. color è 0x00BBGGRR (byte basso rosso) per i contorni. brushColor/brushStyle sono memorizzati ma non usati nel rendering: nessun riempimento. worldNum<0 mostra su ogni mappa, altrimenti solo su quella indicata. Il testo usa il carattere della mappa al primo punto (+3 pixel nelle altre forme), non il colore del contorno.

Fonte del progetto: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; funzione `DrawYokoMapFigures`.

#### 5. YokoFigureColor

kind: 0 linea, 1 ellisse (32 segmenti del contorno), 2 contorno rettangolare, 3 freccia, 4 testo. coord=0 trasforma le coordinate del mondo sulla mappa; coord=1 usa pixel relativi all’area di disegno. x1/y1 e x2/y2 sono estremi/limiti; per una freccia del mondo x2=y2=0 usa Player come inizio e x1/y1 come destinazione. color è 0x00BBGGRR (byte basso rosso) per i contorni. brushColor/brushStyle sono memorizzati ma non usati nel rendering: nessun riempimento. worldNum<0 mostra su ogni mappa, altrimenti solo su quella indicata. Il testo usa il carattere della mappa al primo punto (+3 pixel nelle altre forme), non il colore del contorno.

kind: 0 linea, 1 ellisse (32 segmenti del contorno), 2 contorno rettangolare, 3 freccia, 4 testo. coord=0 trasforma le coordinate del mondo sulla mappa; coord=1 usa pixel relativi all’area di disegno. x1/y1 e x2/y2 sono estremi/limiti; per una freccia del mondo x2=y2=0 usa Player come inizio e x1/y1 come destinazione. color è 0x00BBGGRR (byte basso rosso) per i contorni. brushColor/brushStyle sono memorizzati ma non usati nel rendering: nessun riempimento. worldNum<0 mostra su ogni mappa, altrimenti solo su quella indicata. Il testo usa il carattere della mappa al primo punto (+3 pixel nelle altre forme), non il colore del contorno.

Fonte del progetto: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; funzione `YokoFigureColor`.

#### 6. GetPersistentState

WorldMapGump conserva i disegni in un dizionario statico del processo. Script/chat/macro dello stesso mondo/profilo condividono GetPersistentState e il contatore ID; processi Manager distinti non condividono disegni. World.Clear/YokoScripts.Clear e il caricamento del profilo non cancellano né ripristinano il dizionario (solo UserStatics viene ripristinato). I disegni possono sopravvivere a un cambio mondo/profilo nello stesso processo, secondo worldNum; un nuovo stato può riutilizzare un ID esistente. ClearFigures cancella esplicitamente disegni e dati dello stato corrente. Il successo indica dati salvati/eliminati, non la visualizzazione.

WorldMapGump conserva i disegni in un dizionario statico del processo. Script/chat/macro dello stesso mondo/profilo condividono GetPersistentState e il contatore ID; processi Manager distinti non condividono disegni. World.Clear/YokoScripts.Clear e il caricamento del profilo non cancellano né ripristinano il dizionario (solo UserStatics viene ripristinato). I disegni possono sopravvivere a un cambio mondo/profilo nello stesso processo, secondo worldNum; un nuovo stato può riutilizzare un ID esistente. ClearFigures cancella esplicitamente disegni e dati dello stato corrente. Il successo indica dati salvati/eliminati, non la visualizzazione.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `GetPersistentState`.

#### 7. SetYokoMapFigure

kind deve essere 0..4, coord 0..1 e FigureID positivo. WorldMapGump.SetYokoMapFigure restituisce 0 al di fuori di questi limiti.

kind deve essere 0..4, coord 0..1 e FigureID positivo. WorldMapGump.SetYokoMapFigure restituisce 0 al di fuori di questi limiti.

Fonte del progetto: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; funzione `SetYokoMapFigure`.

Se bridge fallisce, il record runtime esistente non viene sostituito. In caso di successo, SerializeMapFigure viene salvato con i campi numerici e il testo 10. La figura è solo locale, non un elemento del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Sostituisce la descrizione di una figura esistente sulla mappa locale.
#
# Integer Boolean: 1 - l'analisi ha avuto successo e bridge.SetMapFigure ha restituito un risultato diverso da zero, dopo
# perché la voce è stata aggiornata; 0 - nessun ID, errore nel campo di testo struttura/numerico o bridge
# rifiutato.

Sub Main()
    # Sostituisce la descrizione di una figura esistente sulla mappa locale.

    # Sostituisce la descrizione di una figura esistente sulla mappa locale.
    Dim figure(8)
    figure[0] = 0
    figure[1] = 0
    figure[2] = 100
    figure[3] = 100
    figure[4] = 101
    figure[5] = 101
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sostituisce la descrizione di una figura esistente sulla mappa locale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Sostituisce la descrizione di una figura esistente sulla mappa locale.
#
# Integer Boolean: 1 - l'analisi ha avuto successo e bridge.SetMapFigure ha restituito un risultato diverso da zero, dopo
# perché la voce è stata aggiornata; 0 - nessun ID, errore nel campo di testo struttura/numerico o bridge
# rifiutato.

Sub Main()
    # TryMapFigureArg accetta Array o |String. Vengono convertiti i primi campi 9; testo numerico
    # TryStr2Int è selezionato. Visualizzazione/immissione breve non supportata: 0, errori di conversione
    # altri tipi possono interrompere lo script.

    # TryMapFigureArg accetta Array o |String. Vengono convertiti i primi campi 9; il testo numerico viene controllato da TryStr2Int. Vista/notazione breve non supportata: 0, altri errori di conversione della vista potrebbero interrompere lo script.
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.UpdateFigure(id, figure))
        UO.RemoveFigure(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- TryMapFigureArg accetta Array o |String. Vengono convertiti i primi campi 9; il testo numerico viene controllato da TryStr2Int. Vista/notazione breve non supportata: 0, altri errori di conversione della vista potrebbero interrompere lo script.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Sostituisce la descrizione di una figura esistente sulla mappa locale.
#
# Integer Boolean: 1 - l'analisi ha avuto successo e bridge.SetMapFigure ha restituito un risultato diverso da zero, dopo
# perché la voce è stata aggiornata; 0 - nessun ID, errore nel campo di testo struttura/numerico o bridge
# rifiutato.

Sub Main()
    # Se bridge fallisce, il record runtime esistente non viene sostituito. In caso di successo, salvato
    # SerializeMapFigure con 10 campi numerici e testo. La figura è solo locale, non lato server
    # soggetto.

    # Se bridge fallisce, il record runtime esistente non viene sostituito. In caso di successo, SerializeMapFigure viene salvato con i campi numerici e il testo 10. La figura è solo locale, non un elemento del server.
    Dim figure = "0|0|100|100|101|101|0|0|0"
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Se bridge fallisce, il record runtime esistente non viene sostituito. In caso di successo, SerializeMapFigure viene salvato con i campi numerici e il testo 10. La figura è solo locale, non un elemento del server.

---

[ru](API-UO-UpdateFigure) · [en](API-UO-UpdateFigure-en) · [uk](API-UO-UpdateFigure-uk) · [de](API-UO-UpdateFigure-de) · [fr](API-UO-UpdateFigure-fr) · [it](API-UO-UpdateFigure-it) · [es](API-UO-UpdateFigure-es) · [zh-tw](API-UO-UpdateFigure-zh-tw) · [ja](API-UO-UpdateFigure-ja) · [ko](API-UO-UpdateFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

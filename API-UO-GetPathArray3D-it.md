# UO.GetPathArray3D

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Calcola una matrice del percorso completo tra due punti nel mondo con controllo dell'altezza e filtri aggiuntivi.

## Sintassi esatta

```text
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any, allowDiagonal:Any) -> Array
```

## Parametri

- `startX` — Mondo iniziale X, 0..65535.
- `startY` — Mondo iniziale Y, 0..65535.
- `startZ` — Altezza iniziale -128..127.
- `finishX` — Mondo di destinazione X, 0..65535.
- `finishY` — Mondo di destinazione Y, 0..65535.
- `finishZ` — Altezza target -128..127.
- `map` — Numero della mappa attualmente caricata, ad esempio UO.WorldNum(). L'altra mappa fornisce un array vuoto che include i corrispondenti X/Y/Z.
- `accuracyXY` — Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in tale tolleranza. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y esatto.
- `accuracyZ` — Tolleranza altezza: abs(Z effettivo - Z richiesto), limitato da 0..255. Lo zero richiede un'altitudine precisa; 255 praticamente disabilita la limitazione di Z.
- `run` — Bandiera da corsa compatibile obbligatoria. La richiesta non sposta nulla; in questa forma Optimized è sempre TRUE, quindi run non cambia la sequenza di celle o il numero di passaggi.
- `maxSteps` — Un limite facoltativo al numero di bordi del percorso, senza un punto iniziale. 0/negativo/assente utilizzare il limite generale 4096. Qui vengono contate le cellule, in contrasto con i cambiamenti osservati in NewMoveXY.
- `maxDistance` — Un limite opzionale sulla distanza iniziale max(abs(dx),abs(dy)) al target. 0/assenza lo disabilita. Questa non è la deviazione consentita durante l'attraversamento e non la lunghezza del percorso trovato.
- `avoidMobiles` — TRUE esclude i caratteri caricati X/Y, eccetto self, tramite snapshot all'inizio della chiamata; L'altezza di questo filtro non viene presa in considerazione. FALSE predefinito. Si applica ancora il normale controllo di autorizzazione del cliente.
- `avoidStatics` — TRUE esclude una cella con qualsiasi voce static, anche una percorribile o ad un'altitudine diversa. FALSE predefinito. Si tratta di un filtro rigoroso e non solo di un divieto di muri invalicabili.
- `allowDoors` — TRUE consente un tentativo di percorso attraverso una tessera porta trovata, anche se una porta chiusa fallisce un normale controllo. L'impostazione predefinita è FALSE. La porta non si apre; l'accesso, Z e la pervietà durante l'esecuzione devono essere nuovamente controllati.
- `allowDiagonal` — TRUE/assenza consente otto direzioni con controllo dell'angolo; FALSE - solo quattro direzioni in avanti.

## Restituisce

Array dai record `[x,y,z]`, ogni campo è Integer. `[0]` dell'array esterno è il punto di partenza; l'ultima voce rientra nella tolleranza target specificata. Il numero di passi è uguale a GetArrayLength(path)-1 solo per un array non vuoto. Un array `[]` vuoto significa che non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il numero di passaggi è 0. Il percorso parziale non viene restituito.

## Comportamento

- La squadra calcola solo il percorso; non avvia il movimento né apre le porte. Per l'esecuzione utilizzare NewMoveXY/MoveXYZ e verificare il proprio risultato.
- La ricerca evita gli ostacoli considerando che le mosse adiacenti hanno lo stesso costo; su una mappa costante si cerca il percorso con il minor numero di passi. Viene controllata l’effettiva pervietà di ciascuna costola, compresa l’altezza e i limiti delle diagonali del cliente.
- Non più di 4096 nodi aperti e non più di 4096 passi. Il limite di lavoro può risultare in una matrice vuota anche se è presente un percorso lungo e complesso; dividere i percorsi lunghi in sezioni.
- Nel client, il calcolo è suddiviso in porzioni fino a 32 nodi con un controllo del budget di circa 1 ms tra i nodi. L'annullamento viene controllato tra una porzione e l'altra. La lettura della carta rimane nel thread del gioco; non è una promessa di un tempo di lettura fisso del singolo disco.
- La mappa può cambiare dopo la verifica: i personaggi si muovono, le porte si chiudono, il server corregge la situazione. L'array risultante è un piano per i dati locali disponibili, non una conferma del server.
- SetBadLocation esclude le celle, SetBadObject esclude le aree attorno a oggetti del mondo caricati idonei. Viene utilizzata un'istantanea delle tue liste runtime al momento della richiesta; i divieti di un altro lancio non vengono ereditati. La validità della cella iniziale non viene controllata: è specificata dal codice chiamante. Non è possibile utilizzare una Z arbitraria all'interno di un muro come posizione di partenza valida.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Register

Calcola una matrice del percorso completo tra due punti nel mondo con controllo dell'altezza e filtri aggiuntivi. La squadra calcola solo il percorso; non avvia il movimento né apre le porte. Per l'esecuzione utilizzare NewMoveXY/MoveXYZ e verificare il proprio risultato. La ricerca evita gli ostacoli considerando che le mosse adiacenti hanno lo stesso costo; su una mappa costante si cerca il percorso con il minor numero di passi. Viene controllata l’effettiva pervietà di ciascuna costola, compresa l’altezza e i limiti delle diagonali del cliente. Non più di 4096 nodi aperti e non più di 4096 passi. Il limite di lavoro può risultare in una matrice vuota anche se è presente un percorso lungo e complesso; dividere i percorsi lunghi in sezioni. Nel client, il calcolo è suddiviso in porzioni fino a 32 nodi con un controllo del budget di circa 1 ms tra i nodi. L'annullamento viene controllato tra una porzione e l'altra. La lettura della carta rimane nel thread del gioco; non è una promessa di un tempo di lettura fisso del singolo disco. La mappa può cambiare dopo la verifica: i personaggi si muovono, le porte si chiudono, il server corregge la situazione. L'array risultante è un piano per i dati locali disponibili, non una conferma del server. SetBadLocation esclude le celle, SetBadObject esclude le aree attorno a oggetti del mondo caricati idonei. Viene utilizzata un'istantanea delle tue liste runtime al momento della richiesta; i divieti di un altro lancio non vengono ereditati. La validità della cella iniziale non viene controllata: è specificata dal codice chiamante. Non è possibile utilizzare una Z arbitraria all'interno di un muro come posizione di partenza valida.

```csharp
                string[] names = { "startX", "startY", "startZ", "finishX", "finishY", "finishZ", "map", "accuracyXY", "accuracyZ", "run", "maxSteps", "maxDistance", "avoidMobiles", "avoidStatics", "allowDoors", "allowDiagonal" };
                metadata.Add(new NativeSubrutineDefinition("UO.GetPathArray3D", capturedArity,
                    values => CompactGetPathArray3D(values),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactGetPathArray3D", names, capturedArity,
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

Il risultato del comando esterno è Array dai record `[x,y,z]`, ogni campo è Integer. `[0]` dell'array esterno è il punto di partenza; l'ultima voce rientra nella tolleranza target specificata. Il numero di passi è uguale a GetArrayLength(path)-1 solo per un array non vuoto. Un array `[]` vuoto significa che non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il numero di passaggi è 0. Il percorso parziale non viene restituito.


## Esempi

### Percorso alla stessa altezza con tolleranza precisa

```vb
# Percorso alla stessa altezza con tolleranza precisa
#
# Calcola una matrice del percorso completo tra due punti nel mondo con controllo dell'altezza e
# filtri aggiuntivi.
#
# Array dai record `[x,y,z]`, ogni campo è Integer. `[0]` dell'array esterno è il punto di
# partenza; l'ultima voce rientra nella tolleranza target specificata. Il numero di passi è
# uguale a GetArrayLength(path)-1 solo per un array non vuoto. Un array `[]` vuoto significa che
# non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni
# o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il
# numero di passaggi è 0. Il percorso parziale non viene restituito.

SUB Main()
    # I primi tre valori sono gli originali X/Y/Z; i prossimi tre sono lo scopo.
    # map=WorldNum(), accuracyXY=0, accuracyZ=0 richiedono una posizione precisa. run=FALSE non
    # attiva la camminata.

    # I primi tre valori sono gli originali X/Y/Z; i prossimi tre sono lo scopo.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, FALSE)
    IF GetArrayLength(path) > 0 THEN
        UO.Print('Steps: ' + STR(GetArrayLength(path) - 1))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- I primi tre valori sono gli originali X/Y/Z; i prossimi tre sono lo scopo.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 richiedono una posizione precisa. run=FALSE non attiva la camminata.

### Tutti i parametri con filtri

```vb
# Tutti i parametri con filtri
#
# Calcola una matrice del percorso completo tra due punti nel mondo con controllo dell'altezza e
# filtri aggiuntivi.
#
# Array dai record `[x,y,z]`, ogni campo è Integer. `[0]` dell'array esterno è il punto di
# partenza; l'ultima voce rientra nella tolleranza target specificata. Il numero di passi è
# uguale a GetArrayLength(path)-1 solo per un array non vuoto. Un array `[]` vuoto significa che
# non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni
# o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il
# numero di passaggi è 0. Il percorso parziale non viene restituito.

SUB Main()
    # Obiettivo 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE rimane un flag di compatibilità.
    # maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE,
    # allowDiagonal=FALSE. L'array potrebbe essere vuoto.
    # L'altezza delle porte è un presupposto di pianificazione; non vi è alcuna garanzia di apertura
    # e passaggio.

    # Obiettivo 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE rimane un flag di compatibilità.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, TRUE, 80, 30, TRUE, FALSE, TRUE, FALSE)
    UO.Print('Points: ' + STR(GetArrayLength(path)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Obiettivo 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE rimane un flag di compatibilità.
- maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE, allowDiagonal=FALSE. L'array potrebbe essere vuoto.
- L'altezza delle porte è un presupposto di pianificazione; non vi è alcuna garanzia di apertura e passaggio.

### Leggi l'ultimo punto raggiunto

```vb
# Leggi l'ultimo punto raggiunto
#
# Calcola una matrice del percorso completo tra due punti nel mondo con controllo dell'altezza e
# filtri aggiuntivi.
#
# Array dai record `[x,y,z]`, ogni campo è Integer. `[0]` dell'array esterno è il punto di
# partenza; l'ultima voce rientra nella tolleranza target specificata. Il numero di passi è
# uguale a GetArrayLength(path)-1 solo per un array non vuoto. Un array `[]` vuoto significa che
# non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni
# o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il
# numero di passaggi è 0. Il percorso parziale non viene restituito.

SUB Main()
    # accuracyXY=2/accuracyZ=5 risolve il punto adatto più vicino; maxSteps=100.
    # last è l'ultima voce del piano, non la posizione attuale del personaggio. La squadra non lo
    # sposta.

    # accuracyXY=2/accuracyZ=5 risolve il punto adatto più vicino; maxSteps=100.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, FALSE, 100)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        VAR last = path[count - 1]
        UO.Print('X=' + STR(last[0]) + ' Y=' + STR(last[1]) + ' Z=' + STR(last[2]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- accuracyXY=2/accuracyZ=5 risolve il punto adatto più vicino; maxSteps=100.
- last è l'ultima voce del piano, non la posizione attuale del personaggio. La squadra non lo sposta.

---

[ru](API-UO-GetPathArray3D) · [en](API-UO-GetPathArray3D-en) · [uk](API-UO-GetPathArray3D-uk) · [de](API-UO-GetPathArray3D-de) · [fr](API-UO-GetPathArray3D-fr) · [it](API-UO-GetPathArray3D-it) · [es](API-UO-GetPathArray3D-es) · [zh-tw](API-UO-GetPathArray3D-zh-tw) · [ja](API-UO-GetPathArray3D-ja) · [ko](API-UO-GetPathArray3D-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

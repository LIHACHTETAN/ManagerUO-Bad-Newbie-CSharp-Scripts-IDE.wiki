# UO.MassPriceMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Consente il trasferimento di massa di articoli da un TYPE con determinazione automatica dei prezzi nell'inventario del fornitore. La fonte è determinata dal primo trasferimento manuale. Ogni stack viene trasferito nel suo insieme ed è considerato uno item; dopo la sua richiesta di prezzo, il cliente risponde e solo dopo continua la coda.

## Sintassi esatta

```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parametri

- `delay` — Il primo parametro è il ritardo tra le richieste di trasferimento in millisecondi, un numero intero da 0 a 2147483647. 350 significa 0,35 secondi. Con 0, non viene inviato più di un trasferimento successivo per frame di gioco. Nessun ritardo viene aggiunto a GrabDelay. Un valore negativo disabilita la modalità e cancella la coda; per lo spegnimento è preferibile la notazione in chiaro UO.MassPriceMove().
- `quantity` — Il secondo parametro è il limite TOTALE dei singoli elementi dell'oggetto (items), compreso il primo trasferimento manuale. Una pila/pila conta come uno item, indipendentemente dalla quantità al suo interno. 50 significa fino a 50 pile intere o 50 singoli articoli. Lo stack NON viene diviso a questo limite. 0 - tutti adatti items. Non sono ammessi valori negativi.
- `type` — Il terzo parametro è il codice del tipo di articolo (Graphic/Type), un numero intero 0..65535, ad esempio 0x0EED o la stringa "0x0EED" per l'oro. Questo NON è serial/ID e NON il nome AddObject. 0 determina il tipo mediante il primo trasferimento manuale. Con un tipo esplicito, il trascinamento di un altro tipo non attiva la coda; La modalità continua ad attendere un elemento adatto.
- `price` — Il quarto parametro richiesto è il prezzo intero 0..2147483647 per ogni item/stack completamente esposto. 0 significa gratuito, senza interruzioni. Il prezzo negativo viene rifiutato.
- `destination` — Il quinto parametro facoltativo è serial o il nome del contenitore salvato nell'inventario del tuo fornitore. Se assente viene prelevato dal reset manuale. Uno zaino normale, una cassa a terra e destination=0 vengono qui deviati: è impossibile fissare un prezzo a terra.
- `x` — Il sesto parametro è X all'interno del contenitore del venditore: -1 o 65535 per il posizionamento automatico, altrimenti 0..65535. Indicato solo insieme a Y e Z.
- `y` — Il settimo parametro è Y all'interno del contenitore del venditore: -1/65535 per il posizionamento automatico, altrimenti 0..65535. Indicato solo insieme a X e Z.
- `z` — L'ottavo parametro è l'altezza -128..127, solitamente 0 all'interno del container. Senza X/Y/Z espliciti, con un dato destination, vengono utilizzati -1,-1,0; Quando si assegna manualmente, viene presa la posizione di ripristino.

## Restituisce

Unit: nessun valore. Activate MassPriceMove include l'attesa del campione manuale. I messaggi di trasferimento e di prezzo indicano le richieste inviate e non una garanzia di accettazione da parte del server.

## Comportamento

- Moduli con argomenti 0, 4, 5 o 8. Ordine esatto: delay, quantity, type, price, destination, x, y, z. Le triple di coordinate parziali non sono supportate.
- Innanzitutto, chiama il comando, quindi prendi e trascina l'intero elemento appropriato. Il tipo 0 lo ricorda TYPE; un tipo esplicito ignora gli avvolgimenti manuali di altri tipi. La fonte è sempre tratta dal primo elemento idoneo.
- La quantità comprende il primo manuale item. 50 significa 50 stack completi da 100, non unità 50 dallo stack. 0 - tutti gli oggetti diritti adatti. Il colore non viene filtrato e i contenitori nidificati non vengono espansi.
- Si applicano le regole di riconoscimento della richiesta di prezzo AllPrice, tra cui ASCII/Unicode e 10 attesa al secondo. Pausa delay - intervallo minimo: un server lento lo aumenta per non confondere i prezzi.
- Non è necessario abilitare la modalità generale AllPrice. Il prezzo di questa operazione ha la precedenza su AllPrice. Non è consigliabile modificare il prezzo di AllPrice o trasferire manualmente articoli aggiuntivi durante la coda: una risposta sconosciuta o un guasto del server interrompono la coda.
- MassPriceMove() disattiva la coda di trasferimento corrente e annulla la risposta del prezzo in sospeso; viene mantenuta la generale AllPrice, se abilitata separatamente. TerminateAll() disattiva entrambe le modalità. Questa è la stessa coda con MassMove: la nuova attivazione sostituisce quella vecchia.
- Se la richiesta di prezzo non viene riconosciuta, il comando lascia la finestra di dialogo per l'inserimento manuale e interrompe ulteriori trasferimenti. Anche il guasto del server, la morte, la modifica della mappa e l'oggetto/contenitore non disponibile smettono di funzionare.
- Chiamando correttamente più volte lo stesso comando, mentre la modalità è ancora in attesa del primo trascinamento del mouse, si disattiva l'attesa: Deactivate MassMove/MassPriceMove appare direttamente nella finestra di gioco. La chiamata successiva riattiva la modalità. Dopo il primo trasferimento, utilizza il modulo senza argomenti per interrompere la coda rimanente. Le richieste già inviate non vengono annullate.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Consente il trasferimento di massa di articoli da un TYPE con determinazione automatica dei prezzi nell'inventario del fornitore. La fonte è determinata dal primo trasferimento manuale. Ogni stack viene trasferito nel suo insieme ed è considerato uno item; dopo la sua richiesta di prezzo, il cliente risponde e solo dopo continua la coda.

Moduli registrati:
```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

Moduli con argomenti 0, 4, 5 o 8. Ordine esatto: delay, quantity, type, price, destination, x, y, z. Le triple di coordinate parziali non sono supportate.

Frammento verificato C#:
```csharp
case "masspricemove":
                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);
                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),
                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),
                        NumberConversions.ToInt(arguments[3]),
                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,
                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. MassPriceMove

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Innanzitutto, chiama il comando, quindi prendi e trascina l'intero elemento appropriato. Il tipo 0 lo ricorda TYPE; un tipo esplicito ignora gli avvolgimenti manuali di altri tipi. La fonte è sempre tratta dal primo elemento idoneo.

Frammento testato C#:
```csharp
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)
            => Invoke(() =>
            {
                _manager.CancelVendorPrices();
                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);
            });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `MassPriceMove`.

Unit: nessun valore. Activate MassPriceMove include l'attesa del campione manuale. I messaggi di trasferimento e di prezzo indicano le richieste inviate e non una garanzia di accettazione da parte del server.


## Esempi

### Sposta gli stack 50 con il prezzo, determinandone la tipologia con il mouse

```vb
# Sposta gli stack 50 con il prezzo, determinandone la tipologia con il mouse
#
# Consente il trasferimento di massa di articoli di un TYPE con determinazione del prezzo automatica nell'inventario
# il tuo venditore. La fonte è determinata dal primo trasferimento manuale. Ogni stack viene trasferito interamente
# ed è considerato uno item; dopo aver chiesto un prezzo, il cliente risponde e solo dopo prosegue
# coda.
#
# Unit: nessun valore. Activate MassPriceMove include l'attesa del campione manuale. Messaggi su
# trasferimento e prezzo significano richieste inviate e non garanzia di accettazione da parte del server.

# delay=350 ms; quantity=50 items individuale, incluso il primo manuale; type=0 ricorda TYPE
# campione; price=125 per ogni item nella sua interezza.
# Mancano destination e coordinate: trascina il campione direttamente nell'inventario del tuo venditore.
# Se gli stack originali sono 100, verrà trasferito un massimo di stack completi 50. Ciascuno riceve un prezzo di 125
# dopo la richiesta del server.

SUB StockVendor()
    UO.MassPriceMove(350, 50, 0, 125)
    UO.Print('Drag one complete stack into your vendor bag')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay=350 ms; quantity=50 items individuale, incluso il primo manuale; type=0 ricorda il campione TYPE; price=125 per ogni item nella sua interezza.
- Mancano destination e coordinate: trascina il campione direttamente nell'inventario del tuo venditore.
- Se gli stack originali sono 100, verrà trasferito un massimo di stack completi 50. Ciascuno riceve un prezzo di 125 dopo una richiesta del server.

### Tutti gli articoli di tipo noto nella borsa del venditore selezionato

```vb
# Tutti gli articoli di tipo noto nella borsa del venditore selezionato
#
# Consente il trasferimento di massa di articoli di un TYPE con determinazione del prezzo automatica nell'inventario
# il tuo venditore. La fonte è determinata dal primo trasferimento manuale. Ogni stack viene trasferito interamente
# ed è considerato uno item; dopo aver chiesto un prezzo, il cliente risponde e solo dopo prosegue
# coda.
#
# Unit: nessun valore. Activate MassPriceMove include l'attesa del campione manuale. Messaggi su
# trasferimento e prezzo significano richieste inviate e non garanzia di accettazione da parte del server.

# AddObject ti chiede di selezionare una borsa del venditore e la salva come vendor_bag. Questa è la destinazione ID;
# type rimane il codice 0x0F7A.
# delay=500, quantity=0 nessun limite, type=0x0F7A, price=250, destination=vendor_bag.
# X/Y/Z mancante: -1,-1,0. Per avviare la coda trascina manualmente un elemento
# tipo appropriato; da esso si determina la borsa originaria.

SUB StockKnownType()
    UO.AddObject('vendor_bag')
    UO.MassPriceMove(500, 0, '0x0F7A', 250, 'vendor_bag')
    UO.Print('Now drag one matching item from the source')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- AddObject ti chiede di selezionare una borsa del venditore e la salva come vendor_bag. Questa è la destinazione ID; type rimane il codice 0x0F7A.
- delay=500, quantity=0 nessun limite, type=0x0F7A, price=250, destination=vendor_bag.
- X/Y/Z mancante: -1,-1,0. Per avviare una coda, trascina manualmente un elemento del tipo appropriato; da esso si determina la borsa originaria.

### Specificare tutti gli otto parametri e inserirli nella borsa

```vb
# Specificare tutti gli otto parametri e inserirli nella borsa
#
# Consente il trasferimento di massa di articoli di un TYPE con determinazione del prezzo automatica nell'inventario
# il tuo venditore. La fonte è determinata dal primo trasferimento manuale. Ogni stack viene trasferito interamente
# ed è considerato uno item; dopo aver chiesto un prezzo, il cliente risponde e solo dopo prosegue
# coda.
#
# Unit: nessun valore. Activate MassPriceMove include l'attesa del campione manuale. Messaggi su
# trasferimento e prezzo significano richieste inviate e non garanzia di accettazione da parte del server.

# delay=350 ms; quantity=10 pieno items; type=itemType=0x0EED; price=1000 per ogni pieno
# pila
# destination=vendorBag - borse ID reali dal tuo fornitore, sostituisci l'esempio. Questo è il quinto parametro
# non il quarto.
# x=60, y=70 - spazio all'interno di questa borsa, z=0. Queste non sono le coordinate del personaggio sulla mappa.
# Una volta richiamato, trascina e rilascia manualmente il campione appropriato dalla sorgente. Se il server rifiuta
# collocamento, ulteriori richieste verranno risolte.

SUB StockAtPosition()
    VAR itemType = '0x0EED'
    VAR vendorBag = '0x40005678'
    UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay=350 ms; quantity=10 pieno items; type=itemType=0x0EED; price=1000 per ogni pila completa.
- destination=vendorBag - borse ID reali dal tuo fornitore, sostituisci l'esempio. Questo è il quinto parametro, non il quarto.
- x=60, y=70 - spazio all'interno di questa borsa, z=0. Queste non sono le coordinate del personaggio sulla mappa.
- Una volta richiamato, trascina e rilascia manualmente il campione appropriato dalla sorgente. Se il server rifiuta il posizionamento, ulteriori richieste vengono interrotte.

### Annulla coda e risposta al prezzo in attesa

```vb
# Annulla coda e risposta al prezzo in attesa
#
# Consente il trasferimento di massa di articoli di un TYPE con determinazione del prezzo automatica nell'inventario
# il tuo venditore. La fonte è determinata dal primo trasferimento manuale. Ogni stack viene trasferito interamente
# ed è considerato uno item; dopo aver chiesto un prezzo, il cliente risponde e solo dopo prosegue
# coda.
#
# Unit: nessun valore. Activate MassPriceMove include l'attesa del campione manuale. Messaggi su
# trasferimento e prezzo significano richieste inviate e non garanzia di accettazione da parte del server.

# Senza argomenti, il comando disattiva la coda di trasferimento di massa condivisa e cancella la coda in sospeso.
# risposta dei prezzi.
# I prezzi e i trasferimenti già accettati dal server non vengono ripristinati. Per interrompere altre procedure e
# AllPrice incluso separatamente utilizzare UO.TerminateAll().

SUB StopVendorTransfer()
    UO.MassPriceMove()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Senza argomenti, il comando disattiva la coda generale dei trasferimenti di massa e cancella la risposta sul prezzo in sospeso.
- I prezzi e i trasferimenti già accettati dal server non vengono ripristinati. Per interrompere altre procedure e abilitare AllPrice separatamente, utilizzare UO.TerminateAll().

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-MassPriceMove) · [en](API-UO-MassPriceMove-en) · [uk](API-UO-MassPriceMove-uk) · [de](API-UO-MassPriceMove-de) · [fr](API-UO-MassPriceMove-fr) · [it](API-UO-MassPriceMove-it) · [es](API-UO-MassPriceMove-es) · [zh-tw](API-UO-MassPriceMove-zh-tw) · [ja](API-UO-MassPriceMove-ja) · [ko](API-UO-MassPriceMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

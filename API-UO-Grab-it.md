# UO.Grab

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.

## Sintassi esatta

```text
UO.Grab() -> Integer
UO.Grab(Count:Any, ObjID:Any) -> Any
UO.Grab(amount:Any, item:Any, container:Any) -> Integer
UO.Grab(amount:Any, item:Any, container:Any, timeout:Any) -> Integer
UO.Grab(amount:Integer, id:Integer) -> Integer
UO.Grab(amount:Integer, id:String) -> Integer
UO.Grab(amount:String, id:String) -> Integer
UO.Grab(id:Any) -> Integer
```

## Parametri

- `id` — Serial/alias articolo. Senza argomenti inizia la selezione interattiva; con un argomento viene presa esattamente l'unità 1 di questo elemento.
- `item` — Serial/alias articolo. Senza argomenti inizia la selezione interattiva; con un argomento viene presa esattamente l'unità 1 di questo elemento.
- `ObjID` — Serial/alias articolo. Senza argomenti inizia la selezione interattiva; con un argomento viene presa esattamente l'unità 1 di questo elemento.
- `amount` — Nelle forme 2..4, la quantità è il primo argomento, poi item. 0 significa l'intero stack secondo le regole di MoveItem; non modificare l'ordine con la forma Grab(item).
- `Count` — Nelle forme 2..4, la quantità è il primo argomento, poi item. 0 significa l'intero stack secondo le regole di MoveItem; non modificare l'ordine con la forma Grab(item).
- `container` — Solo moduli 3/4: assegnazione esplicita. Senza di esso - state.ReceivingContainer, se >0, altrimenti backpack. Le linee self/my/backpack nella destinazione indicano uno zaino; ground - terra.
- `timeout` — Solo il formato 4, millisecondi. Inviato a CompactMoveItem in attesa di conferma; le coordinate ground sono prese da self, container - 0xFFFF/0xFFFF/0.

## Restituisce

Integer Boolean: 1 - si accetta la scelta interattiva, oppure si accetta/conferma il trasferimento secondo il modulo selezionato; 0 - guasto/articolo non adatto. Un risultato senza argomenti non significa che l'elemento è già stato trasferito.

## Comportamento

- CompactGrab mantiene la forma storica Grab(item)=1 unità. I moduli senza timeout utilizzano CompactMoveItem senza forzare l'attesa di conferma; la forma con timeout specifica wait=true.
- Serial 0 dà immediatamente 0. Gli oggetti non risolti/inappropriati vengono controllati ulteriormente da MoveItem. Le regole del server, stack amount e il contenitore corrente influiscono sul risultato. Tre/quattro argomenti non sono coordinate drop.
- amount<=0 richiede l’intera pila. Con timeout, un valore negativo diventa 0 e avviene almeno un controllo locale; tra i controlli si attendono 10 ms. Una parte della pila si verifica dalla riduzione della quantità sorgente; l’intera pila dalla destinazione e, a terra, X/Y/Z. Sono osservazioni del mondo, non una nuova conferma di protocollo correlata; uno stato già corrispondente può riuscire subito. Il timeout restituisce 0 anche dopo un possibile invio.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. CompactGrab

Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.

CompactGrab mantiene la forma storica Grab(item)=1 unità. I moduli senza timeout utilizzano CompactMoveItem senza forzare l'attesa di conferma; la forma con timeout specifica wait=true.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CompactGrab`.

#### 2. CompactMoveItem

CompactGrab mantiene la forma storica Grab(item)=1 unità. I moduli senza timeout utilizzano CompactMoveItem senza forzare l'attesa di conferma; la forma con timeout specifica wait=true.

Serial 0 dà immediatamente 0. Gli oggetti non risolti/inappropriati vengono controllati ulteriormente da MoveItem. Le regole del server, stack amount e il contenitore corrente influiscono sul risultato. Tre/quattro argomenti non sono coordinate drop.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CompactMoveItem`.

#### 3. RequestInteractiveGrabTarget

Serial 0 dà immediatamente 0. Gli oggetti non risolti/inappropriati vengono controllati ulteriormente da MoveItem. Le regole del server, stack amount e il contenitore corrente influiscono sul risultato. Tre/quattro argomenti non sono coordinate drop.

Integer Boolean: 1 - si accetta la scelta interattiva, oppure si accetta/conferma il trasferimento secondo il modulo selezionato; 0 - guasto/articolo non adatto. Un risultato senza argomenti non significa che l'elemento è già stato trasferito.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RequestInteractiveGrabTarget`.

#### 4. WaitForMoveConfirmation

amount<=0 richiede l’intera pila. Con timeout, un valore negativo diventa 0 e avviene almeno un controllo locale; tra i controlli si attendono 10 ms. Una parte della pila si verifica dalla riduzione della quantità sorgente; l’intera pila dalla destinazione e, a terra, X/Y/Z. Sono osservazioni del mondo, non una nuova conferma di protocollo correlata; uno stato già corrispondente può riuscire subito. Il timeout restituisce 0 anche dopo un possibile invio.

amount<=0 richiede l’intera pila. Con timeout, un valore negativo diventa 0 e avviene almeno un controllo locale; tra i controlli si attendono 10 ms. Una parte della pila si verifica dalla riduzione della quantità sorgente; l’intera pila dalla destinazione e, a terra, X/Y/Z. Sono osservazioni del mondo, non una nuova conferma di protocollo correlata; uno stato già corrispondente può riuscire subito. Il timeout restituisce 0 anche dopo un possibile invio.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitForMoveConfirmation`.

Serial 0 dà immediatamente 0. Gli oggetti non risolti/inappropriati vengono controllati ulteriormente da MoveItem. Le regole del server, stack amount e il contenitore corrente influiscono sul risultato. Tre/quattro argomenti non sono coordinate drop.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.
#
# Integer Boolean: 1 - selezione interattiva accettata o trasferimento accettato/confermato secondo
# modulo selezionato; 0 - guasto/articolo non adatto. Un risultato inconcludente non significa
# che l'articolo è già stato trasferito.

Sub Main()
    # Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.

    # Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.
    Dim accepted = UO.Grab()
    UO.Print(accepted)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.
#
# Integer Boolean: 1 - selezione interattiva accettata o trasferimento accettato/confermato secondo
# modulo selezionato; 0 - guasto/articolo non adatto. Un risultato inconcludente non significa
# che l'articolo è già stato trasferito.

Sub Main()
    # CompactGrab mantiene la forma storica Grab(item)=1 unità. Moduli senza utilizzo di timeout
    # CompactMoveItem senza attesa forzata di conferma; la forma con timeout specifica wait=true.

    # CompactGrab mantiene la forma storica Grab(item)=1 unità. I moduli senza timeout utilizzano CompactMoveItem senza forzare l'attesa di conferma; la forma con timeout specifica wait=true.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab("lastobject"))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- CompactGrab mantiene la forma storica Grab(item)=1 unità. I moduli senza timeout utilizzano CompactMoveItem senza forzare l'attesa di conferma; la forma con timeout specifica wait=true.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.
#
# Integer Boolean: 1 - selezione interattiva accettata o trasferimento accettato/confermato secondo
# modulo selezionato; 0 - guasto/articolo non adatto. Un risultato inconcludente non significa
# che l'articolo è già stato trasferito.

Sub Main()
    # Serial 0 dà immediatamente 0. Gli oggetti non risolti/inappropriati vengono controllati ulteriormente da MoveItem.
    # Le regole del server, stack amount e il contenitore corrente influiscono sul risultato. Tre/quattro argomenti
    # non sono le coordinate drop.

    # Serial 0 dà immediatamente 0. Gli oggetti non risolti/inappropriati vengono controllati ulteriormente da MoveItem. Le regole del server, stack amount e il contenitore corrente influiscono sul risultato. Tre/quattro argomenti non sono coordinate drop.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab(0, "lastobject", "backpack", 2000))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Serial 0 dà immediatamente 0. Gli oggetti non risolti/inappropriati vengono controllati ulteriormente da MoveItem. Le regole del server, stack amount e il contenitore corrente influiscono sul risultato. Tre/quattro argomenti non sono coordinate drop.

---

[ru](API-UO-Grab) · [en](API-UO-Grab-en) · [uk](API-UO-Grab-uk) · [de](API-UO-Grab-de) · [fr](API-UO-Grab-fr) · [it](API-UO-Grab-it) · [es](API-UO-Grab-es) · [zh-tw](API-UO-Grab-zh-tw) · [ja](API-UO-Grab-ja) · [ko](API-UO-Grab-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

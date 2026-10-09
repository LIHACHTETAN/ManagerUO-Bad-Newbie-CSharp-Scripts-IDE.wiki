# UO.EquipT

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trova l'oggetto dello graphic/type specificato nello zaino e tenta di inserirlo nel livello del carattere specificato. Ad esempio, ti consente di equipaggiare un pugnale senza uno serial salvato. La squadra non seleziona il corpo del personaggio: 0x0190/0x0191 non sono esempi di armi adatti qui.

## Nomi e numeri dei livelli

| Numero | Nomi di stringhe validi |
| ---: | --- |
| 0 | `Invalid` |
| 1 | `Rhand`, `RightHand`, `OneHanded` |
| 2 | `Lhand`, `LeftHand`, `TwoHanded` |
| 3 | `Shoes` |
| 4 | `Pants` |
| 5 | `Shirt` |
| 6 | `Hat`, `Helmet` |
| 7 | `Gloves` |
| 8 | `Ring` |
| 9 | `Talisman` |
| 10 | `Neck`, `Necklace` |
| 11 | `Hair` |
| 12 | `Waist` |
| 13 | `Torso` |
| 14 | `Brace`, `Bracelet` |
| 15 | `Face` |
| 16 | `Beard` |
| 17 | `Tunic` |
| 18 | `Ear`, `Earrings` |
| 19 | `Arms` |
| 20 | `Cloak` |
| 21 | `Bpack`, `Backpack`, `BackpackLayer` |
| 22 | `Robe` |
| 23 | `Skirt` |
| 24 | `Legs` |
| 25 | `Mount` |
| 26 | `Rstk`, `ShopBuyRestock` |
| 27 | `NRstk`, `ShopBuy` |
| 28 | `Sell`, `ShopSell` |
| 29 | `Bank` |

Un nome riconoscibile non rende lo strato adatto ad indossare qualsiasi capo. Invalid (0) viene rifiutato; I livelli caricatore, banca, capelli e cavalcatura non sono normali slot per armi. Per equipaggiare l'oggetto, deve avere i dati appropriati wearable/layer.

## Sintassi esatta

```text
UO.EquipT(layer:Any, type:Any) -> Unit
UO.EquipT(layer:Integer, type:Integer) -> Integer
```

## Parametri

- `layer` — Strato di attrezzatura. Linea "Rhand" - mano destra (1), "Lhand" - mano sinistra (2); è accettabile anche un numero numerico. Tutti i nomi riconosciuti sono elencati nella tabella dei livelli. La stringa "1" non sostituisce il numero 1: un nome di stringa sconosciuto causa un errore. Seleziona il livello attuale dell'oggetto stesso: il comando non cambia il suo slot valido.
- `type` — Un oggetto graphic, ad esempio 0x0F51: un pugnale. Questo non è serial di una cosa specifica e non graphic del corpo mobile. Numero o stringa numerica hex. Il colore non è specificato: viene cercato qualsiasi hue; la ricerca include ricorsivamente i sottocontenitori caricati nello zaino. Le ricerche -1/0xFFFF come wildcard qui sono praticamente inutili per scegliere le armi: verrà presa la prima cosa che potrebbe non corrispondere al layer.

## Restituisce

Il risultato dipende dai tipi di argomenti. Due Integer esatti (ad esempio 1, 0x0F51) selezionano il modulo Equipt e restituiscono Integer 1/TRUE se il client ha accettato l'azione di equipaggiamento, altrimenti 0/FALSE. La stringa layer o type utilizza la forma generale EquipT con il risultato Unit: nessun valore, non assegnare la chiamata a una variabile. La lettera maiuscola del comando non cambia la forma. Nessun modulo attende la conferma del server; Puoi controllare l'articolo che indossi già tramite ObjAtLayer e GetType.

## Comportamento

- Entrambi gli argomenti sono obbligatori. Per prima cosa, FindType cerca un oggetto nello zaino, poi Equip ne verifica l'idoneità. La ricerca aggiorna i risultati complessivi FindItem/FindCount/GetFoundItems. Se ci sono più corrispondenze viene selezionato il primo elemento idoneo alla ricerca; non esiste una scelta separata per qualità, hue o nome.
- Il client controlla il flag wearable, lo strato effettivo dell'oggetto (1..29) e la capacità di sollevarlo. L'articolo deve essere caricato. Il server decide inoltre se è consentito indossarlo; una richiesta locale accettata non dimostra il successo.
- Se non è presente alcun articolo, il modulo Unit visualizza il messaggio No item found; la forma numerica restituisce 0. Se è necessario selezionare un articolo specifico per colore/serial, utilizzare FindType e Equip separati. [UO.Equip](API-UO-Equip-it) accetta ID dell'oggetto trovato.
- Durante l'attesa di una risposta, non avviare contemporaneamente il trasferimento di un altro articolo. Controlla le modifiche al livello anziché ripetere l'azione all'infinito.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. EquipT

La forma generale converte type, lo cerca in backpack e converte il nome/numero in layer.

La chiamata termina con Unit; il risultato bridge.Equip non viene passato allo script.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EquipT`.

#### 2. ExecuteLegacyManualAlias

Il modulo Integer/Integer esegue la stessa ricerca e restituisce il risultato bridge.Equip.

Nessun articolo: 0; Lo serial trovato non è di per sé il risultato di questo comando.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 3. Equip

Controlla wearable, livello oggetti, quindi preleva e invia l'equipaggiamento.

1 indica un'azione locale accettata, non una risposta del server confermata.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Equip`.

Di seguito è riportata la funzione personalizzata completa con attesa limitata. Questo è uno script di esempio, non un comando integrato separato.


## Esempi

### Equipaggia il pugnale in base al nome della stringa di livello

```vb
SUB Main()
    IF UO.Connected() THEN
        # Rhand - strato 1. 0x0F51 - Pugnale graphic nello zaino.
        # Il formato stringa restituisce Unit: chiamata come una riga separata.
        UO.EquipT("Rhand", 0x0F51)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La linea Rhand seleziona il livello di destra. Il pugnale deve essere accessibile in uno zaino carico. Qualsiasi colore; il numero di argomenti è sempre due.

### Gestire l'errore del modulo numerico

```vb
SUB Main()
    # Entrambi gli argomenti Integer: il risultato 1/0 è disponibile.
    VAR accepted = UO.Equipt(1, 0x0F51)
    IF accepted = FALSE THEN
        UO.Print("Dagger equip request was not accepted")
        RETURN
    END IF
    # Il server potrebbe inviare la conferma in un secondo momento.
    WAIT(300)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        UO.AddObject("equipped_dagger", worn)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1 - strato, 0x0F51 - type. FALSE equivale a 0 solo per la forma numerica del risultato. 300 ms - breve attesa per un esempio; l'assenza di qualcosa dopo non dimostra un guasto definitivo del server.

### Funzione completa: indossa e attendi lo type desiderato

```vb
FUNCTION EnsureDagger(timeoutMs)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        RETURN TRUE
    END IF
    IF NOT UO.Equipt(1, 0x0F51) THEN
        RETURN FALSE
    END IF
    VAR started = Now()
    WHILE Now() - started < timeoutMs
        WAIT(50)
        worn = UO.ObjAtLayer(1)
        IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
            RETURN TRUE
        END IF
    WEND
    RETURN FALSE
END FUNCTION

SUB Main()
    # timeoutMs=2000 imposta l'attesa massima in millisecondi. Il controllo di ogni 50 ms non invia riequipaggiamento. TRUE di questa funzione personalizzata significa che il client vede già lo type desiderato sul livello; questo è un controllo più forte della risposta di Equipt che accetta la richiesta.
    IF UO.Connected() AndAlso NOT EnsureDagger(2000) THEN
        UO.Print("Dagger was not confirmed within the timeout")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- timeoutMs=2000 imposta l'attesa massima in millisecondi. Il controllo di ogni 50 ms non invia riequipaggiamento. TRUE di questa funzione personalizzata significa che il client vede già lo type desiderato sul livello; questo è un controllo più forte della risposta di Equipt che accetta la richiesta.

---

[ru](API-UO-EquipT) · [en](API-UO-EquipT-en) · [uk](API-UO-EquipT-uk) · [de](API-UO-EquipT-de) · [fr](API-UO-EquipT-fr) · [it](API-UO-EquipT-it) · [es](API-UO-EquipT-es) · [zh-tw](API-UO-EquipT-zh-tw) · [ja](API-UO-EquipT-ja) · [ko](API-UO-EquipT-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

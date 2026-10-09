# UO.ObjAtLayerEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge un elemento/contenitore nel livello specificato per il carattere caricato specificato.

## Sintassi esatta

```text
UO.ObjAtLayerEx(LayerType:Any, PlayerID:Any) -> Integer
```

## Parametri

- `LayerType` — Numero di livello numerico 1..29. Accetta un numero intero o una stringa numerica, come 26 o "0x1A". I nomi delle stringhe Rhand/ShopBuyRestock e le costanti dei layer bare non vengono convertiti in numeri qui. Usa un numero.
- `PlayerID` — Carattere Serial/mobile, un numero, una stringa hex o un nome di oggetto risolvibile, ad esempio "self"/"lasttarget". Graphic/type dell'articolo o ID del contenitore stesso non sono adatti.

## Restituisce

Integer: serial dell'oggetto/contenitore sul livello o 0 quando il livello è vuoto/sconosciuto, il numero non è valido o non è caricato alcun Mobile. Questo non è Boolean o il numero del livello.

## Comportamento

- La lettura è locale, senza target, acquisto, apertura contenitore e richiesta rete.
- L'intervallo 1..29 è controllato. La conversione di un parametro stringa inappropriato può causare un errore; Non è necessario passare un nome di livello arbitrario al posto di un numero.
- Per il tuo personaggio con un nome di livello di stringa, è disponibile uno UO.ObjAtLayer separato. Non confondere layer con world Z, l'indice statico o la coordinata Gump.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Attraverso Arg locale si risolve PlayerID e numerico LayerType.

Questo è un convertitore di numeri generico/serial, non ConvertLayer.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ObjAtLayerEx

Nello streaming del gioco, controlla il layer 1..29 e cerca Mobile tramite ID. FindItemByLayer legge lo slot di questo mobile.

Restituisce serial dallo slot, altrimenti 0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ObjAtLayerEx`.

Gli esempi mostrano diversi livelli di negozio e la gestione sicura di un risultato mancante.


## Esempi

### Ricevi un contenitore del negozio ed elenca gli articoli

```vb
SUB Main()
    # ShopBuyRestock: vendor layer 26 (0x1A). Non compra nulla da solo.
    # lasttarget deve contenere ID del venditore NPC selezionato.
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF

    # A ObjAtLayerEx viene trasmesso un numero numerico e non la stringa ShopBuyRestock.
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("ShopBuyRestock container is not loaded")
        RETURN
    END IF
    UO.Print("Shop container ID: " + CStr(shop))

    # Solo contenuti caricati direttamente. Non ci sono costi per la nidificazione.
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        UO.Print(UO.GetName(item) + " | ID: " + CStr(item))
        UO.Print("Graphic: " + CStr(UO.GetType(item)))
        i = i + 1
    WEND
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- LayerType=26; PlayerID=vendor; shop - Contenitore serial. Per GetContent, viene trasmesso shop, non il numero dello strato.
- L'array è indicizzato da 0 alla lunghezza meno 1. Ogni elemento è serial. Un array vuoto significa che non ci sono elementi immediati caricati; l'acquisto non è stato portato a termine.

### Seleziona i prodotti dello graphic desiderato e conta le unità

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("Shop layer is not loaded")
        RETURN
    END IF
    # Tessuto graphic dimostrativo. Sostituire lo graphic/type richiesto.
    VAR wantedType = 0x1766
    VAR stacks = 0
    VAR units = 0
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        IF UO.GetType(item) = wantedType THEN
            stacks = stacks + 1
            # GetQuantity legge il numero di unità in un particolare stack.
            units = units + UO.GetQuantity(item)
        END IF
        i = i + 1
    WEND
    UO.Print("Stacks: " + CStr(stacks) + " | Units: " + CStr(units))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- wantedType è graphic e item è ID di un articolo separato. stacks conta record/stack; units aggiunge la quantità in essi contenuta.
- Si tratta della lettura della quantità già ricevuta, non del saldo garantito da un futuro acquisto. Non c'è nessun prezzo specificato qui.

### Confronta tre livelli di negozio attraverso la procedura completa

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    # Ogni strato viene letto separatamente. I nomi seguenti sono firme, i numeri sono parametri API.
    ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk")
    ShowVendorLayer(vendor, 27, "ShopBuy / NRstk")
    ShowVendorLayer(vendor, 28, "ShopSell / Sell")
END SUB

SUB ShowVendorLayer(vendor, layerNumber, caption)
    VAR container = UO.ObjAtLayerEx(layerNumber, vendor)
    IF container = 0 THEN
        UO.Print(caption + ": not loaded")
        RETURN
    END IF
    VAR items = UO.GetContent(container)
    UO.Print(caption + " | Container ID: " + CStr(container))
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ShowVendorLayer è dichiarato integralmente. vendor - ID NPC, layerNumber - 26/27/28, caption - solo firma.
- I contenitori potrebbero essere sconosciuti al client. 0 viene controllato prima di GetContent: un GetContent(0) esplicito significherebbe chiedere oggetti a terra, cosa che qui non è richiesta.

---

[ru](API-UO-ObjAtLayerEx) · [en](API-UO-ObjAtLayerEx-en) · [uk](API-UO-ObjAtLayerEx-uk) · [de](API-UO-ObjAtLayerEx-de) · [fr](API-UO-ObjAtLayerEx-fr) · [it](API-UO-ObjAtLayerEx-it) · [es](API-UO-ObjAtLayerEx-es) · [zh-tw](API-UO-ObjAtLayerEx-zh-tw) · [ja](API-UO-ObjAtLayerEx-ja) · [ko](API-UO-ObjAtLayerEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

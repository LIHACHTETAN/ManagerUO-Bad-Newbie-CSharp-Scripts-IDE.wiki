# UO.ClientHide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Nasconde con serial un oggetto caricato o un altro personaggio solo nella visualizzazione ClassicUO, inclusi contenitori, paperdoll e oggetti equipaggiati.

## Sintassi esatta

```text
UO.ClientHide(ObjID:Any) -> Any
```

## Parametri

- `ObjID` — Serial dell'oggetto specifico caricato: Integer o hex/stringa decimale. Questo non è graphic/type. Per il nome salvato, utilizzare GetSerial(name). Il parametro è obbligatorio; la vista non appare.

## Restituisce

Integer 1 dopo aver inviato il comando bridge. Il risultato storico non conferma la presenza dell'oggetto: anche per uno serial o self sconosciuto, bridge restituisce un errore e runtime restituisce 1. Non utilizzare questo valore come test per nascondersi con successo. I metadati di compatibilità elencano Any.

## Comportamento

- È richiesto esattamente un argomento. Per la selezione del mouse utilizzare UO.Hide().
- Hide(serial) agisce immediatamente su un oggetto caricato noto. Passa serial di uno stack/oggetto specifico anziché graphic/type. Lo stack selezionato viene completamente nascosto, indipendentemente da Amount.
- L'articolo rimane nel contenitore: quantità, proprietario, contenuto e stato del server non cambiano. FindType/GetContent riesce ancora a trovarlo. Nascondere non è un filtro di ricerca, un riporto, un'eliminazione, un'abilità Hiding o l'invisibilità del server.
- Il contenitore normale, la finestra di scambio e la griglia del bottino non disegnano l'oggetto nascosto e non accettano clic/trascinamenti su di esso. Il flag persiste quando la finestra viene ricostruita e riaperta mentre è in uso lo stesso oggetto caricato.
- L'oggetto equipaggiato scompare da paperdoll, dal piccolo slot e dall'immagine del personaggio. Resta equipaggiato: il livello, l'armatura e lo stato sul server non cambiano. La veste nascosta non si sovrappone più alla biancheria intima. L'immagine del personaggio nel gestore viene aggiornata utilizzando lo stesso flag; l'elenco delle attrezzature effettive rimane disponibile.
- Hide non nasconde il proprio carattere, terrestre e statico. L'inesistente serial dà un messaggio. Nascondere la borsa stessa non chiude la finestra del contenuto già aperta, né nasconde automaticamente ogni articolo incluso.
- Non esiste un comando separato Unhide nell'attuale API. Nascondere appartiene all'istanza dell'oggetto caricato: rimuoverlo dal mondo client e caricarlo nuovamente (ad esempio, quando ci si ricollega) reimposta il flag. La semplice chiusura/apertura di un baule non è un modo garantito per restituire un articolo.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Il ramo clienthide converte ObjID e chiama bridge.ClientHide.

Dopo aver trasmesso la richiesta, restituisce Integer 1 indipendentemente dal guasto di bridge; Questa non è la conferma di un insabbiamento.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClientHide

Controlla l'oggetto caricato e impedisce di nascondere il proprio personaggio.

Imposta un flag locale per un oggetto corrispondente; I dati dell'articolo rimangono nel mondo del cliente.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. Contains

Controlla il flag quando si seleziona un elemento con il mouse.

L'oggetto nascosto non intercetta i clic all'interno del contenitore.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 4. AddToRenderLists

Legge la bandiera prima di disegnare l'oggetto.

L'elemento nascosto non viene aggiunto ai comandi di disegno.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

L'azione osservata è la stessa di Hide(serial), ma il contratto sul valore restituito è diverso: Hide restituisce Unit, ClientHide restituisce Integer 1 dopo aver inviato la richiesta.


## Esempi

### Nascondi l'elemento di ID noto

```vb
# Nascondi l'elemento di ID noto
#
# Nasconde con serial un oggetto caricato o un altro personaggio solo nella visualizzazione
# ClassicUO, inclusi contenitori, paperdoll e oggetti equipaggiati.
#
# Integer 1 dopo aver inviato il comando bridge. Il risultato storico non conferma la presenza
# dell'oggetto: anche per uno serial o self sconosciuto, bridge restituisce un errore e runtime
# restituisce 1. Non utilizzare questo valore come test per nascondersi con successo. I metadati
# di compatibilità elencano Any.

SUB Main()
    # ObjID è un oggetto specifico, non il suo type. Scompare dal display, rimanendo nel suo
    # contenitore.

    # Sostituisci 0x40001234 con l'effettivo serial dell'articolo caricato.
    VAR item = 0x40001234
    IF UO.Exists(item) THEN
        UO.ClientHide(item)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjID è un oggetto specifico, non il suo type. Scompare dal display, rimanendo nel suo contenitore.

### Nascondi lo stack trovato

```vb
# Nascondi lo stack trovato
#
# Nasconde con serial un oggetto caricato o un altro personaggio solo nella visualizzazione
# ClassicUO, inclusi contenitori, paperdoll e oggetti equipaggiati.
#
# Integer 1 dopo aver inviato il comando bridge. Il risultato storico non conferma la presenza
# dell'oggetto: anche per uno serial o self sconosciuto, bridge restituisce un errore e runtime
# restituisce 1. Non utilizzare questo valore come test per nascondersi con successo. I metadati
# di compatibilità elencano Any.

SUB Main()
    # FindType cerca graphic 0x0EED di qualsiasi colore in backpack. Lo serial restituito viene
    # trasferito a ClientHide; l'intero stack è completamente nascosto.

    # FindType cerca graphic 0x0EED di qualsiasi colore in backpack. Lo serial restituito viene trasferito a ClientHide; l'intero stack è completamente nascosto.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.ClientHide(item)
        UO.Print("Amount is still: " + CStr(UO.GetQuantity(item)))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FindType cerca graphic 0x0EED di qualsiasi colore in backpack. Lo serial restituito viene trasferito a ClientHide; l'intero stack è completamente nascosto.

### Usa oggetto con nome

```vb
# Usa oggetto con nome
#
# Nasconde con serial un oggetto caricato o un altro personaggio solo nella visualizzazione
# ClassicUO, inclusi contenitori, paperdoll e oggetti equipaggiati.
#
# Integer 1 dopo aver inviato il comando bridge. Il risultato storico non conferma la presenza
# dell'oggetto: anche per uno serial o self sconosciuto, bridge restituisce un errore e runtime
# restituisce 1. Non utilizzare questo valore come test per nascondersi con successo. I metadati
# di compatibilità elencano Any.

SUB Main()
    # GetSerial risolve il nome decoration salvato in precedenza. L'oggetto deve prima essere
    # caricato, ad esempio aprendo il suo contenitore.

    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # Non controlliamo ClientHide(...) = 1: questa non è una conferma dell'azione.
        UO.ClientHide(item)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetSerial risolve il nome decoration salvato in precedenza. L'oggetto deve prima essere caricato, ad esempio aprendo il suo contenitore.

---

[ru](API-UO-ClientHide) · [en](API-UO-ClientHide-en) · [uk](API-UO-ClientHide-uk) · [de](API-UO-ClientHide-de) · [fr](API-UO-ClientHide-fr) · [it](API-UO-ClientHide-it) · [es](API-UO-ClientHide-es) · [zh-tw](API-UO-ClientHide-zh-tw) · [ja](API-UO-ClientHide-ja) · [ko](API-UO-ClientHide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

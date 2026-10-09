# UO.Hide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove un oggetto caricato o un altro personaggio dalla schermata ClassicUO. Aiuta a rimuovere gli oggetti che interferiscono; funziona con oggetti all'interno di contenitori e scambi, oggetti equipaggiati su paperdoll e nei suoi piccoli slot per equipaggiamento.

## Sintassi esatta

```text
UO.Hide() -> Unit
UO.Hide(serial:Any) -> Unit
```

## Parametri

- `serial` — Numerico serial o relativo hex/stringa decimale. Questo non è type. Per un oggetto con nome, ottenere prima la stringa numerica tramite GetSerial(name). Senza una discussione, appare un obiettivo locale.

## Restituisce

Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type, quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

## Comportamento

- Hide() apre una vista locale e restituisce immediatamente il controllo allo script. Fai clic sull'oggetto su paperdoll, su un oggetto in un contenitore aperto o su un oggetto nel mondo. Escape annulla la selezione.
- Hide(serial) agisce immediatamente su un oggetto caricato noto. Passa serial di uno stack/oggetto specifico anziché graphic/type. Lo stack selezionato viene completamente nascosto, indipendentemente da Amount.
- L'articolo rimane nel contenitore: quantità, proprietario, contenuto e stato del server non cambiano. FindType/GetContent riesce ancora a trovarlo. Nascondere non è un filtro di ricerca, un riporto, un'eliminazione, un'abilità Hiding o l'invisibilità del server.
- Il contenitore normale, la finestra di scambio e la griglia del bottino non disegnano l'oggetto nascosto e non accettano clic/trascinamenti su di esso. Il flag persiste quando la finestra viene ricostruita e riaperta mentre è in uso lo stesso oggetto caricato.
- L'oggetto equipaggiato scompare da paperdoll, dal piccolo slot e dall'immagine del personaggio. Resta equipaggiato: il livello, l'armatura e lo stato sul server non cambiano. La veste nascosta non si sovrappone più alla biancheria intima. L'immagine del personaggio nel gestore viene aggiornata utilizzando lo stesso flag; l'elenco delle attrezzature effettive rimane disponibile.
- Hide non nasconde il proprio carattere, terrestre e statico. L'inesistente serial dà un messaggio. Nascondere la borsa stessa non chiude la finestra del contenuto già aperta, né nasconde automaticamente ogni articolo incluso.
- Non esiste un comando separato Unhide nell'attuale API. Nascondere appartiene all'istanza dell'oggetto caricato: rimuoverlo dal mondo client e caricarlo nuovamente (ad esempio, quando ci si ricollega) reimposta il flag. La semplice chiusura/apertura di un baule non è un modo garantito per restituire un articolo.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. Hide

Chiama RequestInteractiveHideTarget senza argomenti; con serial chiama ClientHide.

Restituisce Unit. Il comando non richiama la competenza Hiding.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Hide`.

#### 2. ClientHide

Nel thread del gioco, controlla l'esistenza dell'oggetto e il divieto di self.

Imposta IsLocallyHiddenByScript; l'oggetto rimane in World.Items/World.Mobiles.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. RequestInteractiveHideTarget

Crea un mirino locale con un gestore di selezione.

Dopo la selezione, controlla l'oggetto e imposta lo stesso flag; la chiamata stessa non blocca lo script.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestInteractiveHideTarget`.

#### 4. Contains

La finestra contenitore legge il flag dell'oggetto corrente quando controlla un colpo del mouse.

L'elemento nascosto non è selezionato. Anche i singoli conduttori rifiutano double-click in ritardo e catturano.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 5. AddToRenderLists

Controlla l'occultamento locale prima di generare comandi di disegno.

Quando nascosto, restituisce false; il ritaglio mondiale AllowedToDraw non viene utilizzato come filtro contenitore.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

#### 6. Contains

L'oggetto della griglia del bottino verifica la stessa bandiera e l'esistenza dell'oggetto.

Un oggetto nascosto o eliminato non accetta clic; AddToRenderLists utilizza lo stesso controllo per il rendering.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Gumps/GridLootGump.cs`; функция `Contains`.

#### 7. HideLocally

Imposta una bandiera locale e richiede un aggiornamento a paperdoll del proprietario dell'oggetto equipaggiato.

L'oggetto nascosto non viene più selezionato con il mouse. I dati dell'apparecchiatura e del server non cambiano.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `HideLocally`.

#### 8. AddToRenderLists

L'immagine dell'oggetto equipaggiato controlla una bandiera locale prima di disegnare e maneggiare il mouse.

L'elemento nascosto non viene disegnato, selezionato o trascinato; lo slot piccolo utilizza lo stesso controllo.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/PaperDollInteractable.cs`; функция `AddToRenderLists`.

#### 9. IsCovered

Determina quali indumenti si sovrappongono agli strati inferiori.

Un oggetto nascosto localmente non è considerato occlusivo. FindItemByLayer restituisce comunque l'attrezzatura effettivamente equipaggiata.

Исходник проекта: `src/ClassicUO.Client/Game/GameObjects/Views/MobileView.cs`; функция `IsCovered`.

Windows non mantiene un elenco obsoleto separato di serial nascosti. Il flag viene letto dall'oggetto ogni volta che si accede ad esso.


## Esempi

### Nascondi un oggetto in una cassa aperta

```vb
# Nascondi un oggetto in una cassa aperta
#
# Rimuove un oggetto caricato o un altro personaggio dalla schermata ClassicUO. Aiuta a rimuovere il disordine
# oggetto; funziona con oggetti all'interno di contenitori e scambi, oggetti equipaggiati su paperdoll e in
# i suoi piccoli slot per l'attrezzatura.
#
# Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type,
# quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

SUB Main()
    # Non ci sono parametri. Dopo aver fatto clic, scompare solo l'elemento selezionato; contenuto del baule sul server
    # non cambia.

    # Apri il forziere, quindi prendi di mira una pila che è d'intralcio.
    # La chiamata non attende un clic: le righe successive vengono eseguite immediatamente.
    UO.Hide()
    UO.Print("Select an item to hide locally")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri. Dopo aver fatto clic, scompare solo l'elemento selezionato; Il contenuto del baule sul server non cambia.

### Nascondi una pila trovata in uno zaino

```vb
# Nascondi una pila trovata in uno zaino
#
# Rimuove un oggetto caricato o un altro personaggio dalla schermata ClassicUO. Aiuta a rimuovere il disordine
# oggetto; funziona con oggetti all'interno di contenitori e scambi, oggetti equipaggiati su paperdoll e in
# i suoi piccoli slot per l'attrezzatura.
#
# Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type,
# quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

SUB Main()
    # Hide ottiene ID del risultato della ricerca, non 0x0EED. Se non viene prodotto alcun risultato, la chiamata non viene eseguita.
    # Unit di Hide non può essere paragonato a true/false.

    # 0x0EED - graphic oro; -1 - qualsiasi colore; backpack - area di ricerca.
    # FindType restituisce serial come stringa; una stringa vuota significa "non trovato".
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item = "" THEN
        UO.Print("No loaded matching item")
        RETURN
    END IF
    UO.Hide(item)
    # Questa è una dimostrazione locale: la quantità di oro non è diminuita.
    UO.Print("Stack amount: " + CStr(UO.GetQuantity(item)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Hide ottiene ID del risultato della ricerca, non 0x0EED. Se non viene prodotto alcun risultato, la chiamata non viene eseguita. Unit di Hide non può essere paragonato a true/false.

### Nascondi un elemento specifico da un oggetto salvato

```vb
# Nascondi un elemento specifico da un oggetto salvato
#
# Rimuove un oggetto caricato o un altro personaggio dalla schermata ClassicUO. Aiuta a rimuovere il disordine
# oggetto; funziona con oggetti all'interno di contenitori e scambi, oggetti equipaggiati su paperdoll e in
# i suoi piccoli slot per l'attrezzatura.
#
# Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type,
# quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

SUB Main()
    # L'oggetto nominato viene prima risolto tramite GetSerial. Il controllo di Exists indica la presenza in
    # memoria piuttosto che nascondere o trasferire con successo.

    # Prima di iniziare, salvare l'oggetto con il nome da decoration a AddObject.
    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # GetSerial restituisce la stringa numerica hex. Hide lo accetta come serial.
        UO.Hide(item)
    ELSE
        UO.Print("Select a loaded object other than self")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'oggetto nominato viene prima risolto tramite GetSerial. Il controllo di Exists significa presenza in memoria, occultamento non riuscito o disponibilità per la migrazione.

### Rimuovi la veste dall'immagine, lasciandola addosso

```vb
# Rimuovi la veste dall'immagine, lasciandola addosso
#
# Rimuove un oggetto caricato o un altro personaggio dalla schermata ClassicUO. Aiuta a rimuovere il disordine
# oggetto; funziona con oggetti all'interno di contenitori e scambi, oggetti equipaggiati su paperdoll e in
# i suoi piccoli slot per l'attrezzatura.
#
# Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type,
# quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

SUB Main()
    # 22 è il numero del livello, non serial o type. Prima ObjAtLayer ottiene serial, poi Hide si nasconde
    # immagine di questa cosa esatta. Non si effettuano rimozione e trasferimento dell'oggetto; riapertura
    # paperdoll non annulla l'occultamento.

    # 22 (0x16) - stratifica Robe per il tuo personaggio.
    # ObjAtLayer restituisce serial dell'oggetto equipaggiato o 0 se il livello è vuoto.
    VAR robe = UO.ObjAtLayer(22)
    IF robe = 0 THEN
        UO.Print("No robe equipped")
        RETURN
    END IF
    # Hide riceve oggetti ID. Il personaggio stesso e il suo equipaggiamento non cambiano sul server.
    UO.Hide(robe)
    # Su paperdoll ora puoi vedere la biancheria intima. La veste rimane nello strato 22.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 22 è il numero del livello, non serial o type. Prima ObjAtLayer riceve serial, poi Hide nasconde l'immagine di questa particolare cosa. Non si effettuano rimozione e trasferimento dell'oggetto; la riapertura di paperdoll non lo mostra.

---

[ru](API-UO-Hide) · [en](API-UO-Hide-en) · [uk](API-UO-Hide-uk) · [de](API-UO-Hide-de) · [fr](API-UO-Hide-fr) · [it](API-UO-Hide-it) · [es](API-UO-Hide-es) · [zh-tw](API-UO-Hide-zh-tw) · [ja](API-UO-Hide-ja) · [ko](API-UO-Hide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.SetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Designa un contenitore di destinazione per i trasferimenti successivi tramite Grab quando nessun altro contenitore è specificato nel trasferimento stesso. Questa è l'impostazione dell'attuale Basic runtime. La squadra non ritira nulla e non si iscrive al trasferimento automatico di qualsiasi articolo ricevuto.

## Sintassi esatta

```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

## Parametri

- `container` — Contenitore Serial, il suo nome salvato, "backpack" o "my". 0 annulla l'assegnazione. Senza argomenti, viene utilizzato lastobject: l'ultimo oggetto applicato, non reimpostato. Se il nome non viene risolto in serial positivo, l'assegnazione viene rimossa. L'installazione stessa non verifica la disponibilità del server e l'idoneità dell'oggetto per la migrazione.

## Restituisce

Unit: nessun valore restituito. Non è possibile utilizzare VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...) o aspettarsi il numero 1 come conferma. Il movimento effettivo viene eseguito da un comando separato, ad esempio Grab.

## Comportamento

- UO.SetCatchBag() e UO.SetReceivingContainer() hanno valori di forma diversi senza argomenti: il primo accetta lastobject, il secondo reimposta il contenitore.
- Reset esplicito: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() o UO.SetCatchBag(0). Dopo il ripristino, Grab utilizza il suo zaino senza uno scopo separato.
- Avere serial installato non significa che il server consentirà di posizionare l'elemento lì. Distanza, esistenza e disponibilità vengono verificate durante il trasferimento vero e proprio.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Designa un container di destinazione per i successivi trasferimenti tramite Grab quando nessun altro container è specificato nel trasferimento stesso. Questa è l'impostazione dell'attuale Basic runtime. La squadra non ritira nulla e non si iscrive al trasferimento automatico di qualsiasi articolo ricevuto.

Moduli registrati:
```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

UO.SetCatchBag() e UO.SetReceivingContainer() hanno valori di forma diversi senza argomenti: il primo accetta lastobject, il secondo reimposta il contenitore.

Frammento testato C#:
```csharp
case "setcatchbag":
                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Unit: nessun valore restituito. Non è possibile utilizzare VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...) o aspettarsi il numero 1 come conferma. Il movimento effettivo viene eseguito da un comando separato, ad esempio Grab.


## Esempi

### Assegna esplicitamente il tuo zaino

```vb
# Assegna esplicitamente il tuo zaino
#
# Assegna un contenitore di destinazione per i trasferimenti successivi tramite Grab quando non è presente alcun trasferimento nel trasferimento stesso
# è specificato un altro contenitore. Questa è l'impostazione dell'attuale Basic runtime. La squadra stessa non solleva nulla
# e non si iscrive al trasferimento automatico di qualsiasi articolo ricevuto.
#
# Unit: nessun valore restituito. Non è possibile utilizzare VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) oppure attendere il numero 1 come conferma. Movimento reale
# eseguito da un comando separato, ad esempio Grab.

SUB Main()
    # Il singolo parametro container riceve la stringa "backpack". Runtime lo risolve in serial
    # il tuo zaino.
    # La chiamata viene scritta su una riga separata senza VAR result perché restituisce Unit. Messaggio Print
    # descrive l'impostazione anziché confermare il trasferimento dell'articolo.

    VAR destination = 'backpack'
    UO.SetCatchBag(destination)
    UO.Print('Receiving container: own backpack')
    # Quindi puoi chiamare Grab per gli articoli necessari.
    # Questa impostazione in sé non sposta gli elementi.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il singolo parametro container riceve la stringa "backpack". Runtime lo permette nello serial del suo zaino.
- La chiamata viene scritta su una riga separata senza VAR result perché restituisce Unit. Il messaggio Print descrive l'impostazione e non conferma il trasferimento dell'articolo.

### Seleziona l'ultimo contenitore utilizzato

```vb
# Seleziona l'ultimo contenitore utilizzato
#
# Assegna un contenitore di destinazione per i trasferimenti successivi tramite Grab quando non è presente alcun trasferimento nel trasferimento stesso
# è specificato un altro contenitore. Questa è l'impostazione dell'attuale Basic runtime. La squadra stessa non solleva nulla
# e non si iscrive al trasferimento automatico di qualsiasi articolo ricevuto.
#
# Unit: nessun valore restituito. Non è possibile utilizzare VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) oppure attendere il numero 1 come conferma. Movimento reale
# eseguito da un comando separato, ad esempio Grab.

SUB Main()
    # Questo sovraccarico non ha parametri: internamente il nome è lastobject.
    # Le parentesi vuote non significano reset. Preseleziona un contenitore adatto con un doppio normale
    # clicca La disponibilità della borsa per il trasporto effettivo dipende dallo stato attuale del gioco.

    # Prima di iniziare, fai doppio clic sulla borsa desiderata nel gioco.
    # L'ultimo oggetto utilizzato dovrebbe essere questa borsa.
    UO.SetCatchBag()
    UO.Print('Destination taken from lastobject')
    # I successivi Grab utilizzano questa assegnazione.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Questo sovraccarico non ha parametri: internamente il nome è lastobject.
- Le parentesi vuote non significano reset. Preselezionare il contenitore appropriato semplicemente facendo doppio clic. La disponibilità delle borse per il trasporto effettivo dipende dallo stato attuale del gioco.

### Imposta serial specifico e quindi restituisce l'assegnazione standard

```vb
# Imposta serial specifico e quindi restituisce l'assegnazione standard
#
# Assegna un contenitore di destinazione per i trasferimenti successivi tramite Grab quando non è presente alcun trasferimento nel trasferimento stesso
# è specificato un altro contenitore. Questa è l'impostazione dell'attuale Basic runtime. La squadra stessa non solleva nulla
# e non si iscrive al trasferimento automatico di qualsiasi articolo ricevuto.
#
# Unit: nessun valore restituito. Non è possibile utilizzare VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) oppure attendere il numero 1 come conferma. Movimento reale
# eseguito da un comando separato, ad esempio Grab.

SUB Main()
    # Nella prima chiamata, container=bag contiene la stringa hex serial. 0x40001234 - esempio, è obbligatorio
    # sostituisci con il tuo valore.
    # Nella seconda chiamata, container=0 annulla l'assegnazione. Il seguente Grab senza un contenitore esplicito
    # utilizzare uno zaino.
    # Il ripristino si trova dopo il blocco di trasporto previsto. L'installazione e il ripristino non vengono restituiti
    # risultato e non spostare gli oggetti da soli.

    # Sostituisci il serial approssimativo con serial del tuo bagaglio disponibile.
    VAR bag = '0x40001234'
    UO.SetCatchBag(bag)
    UO.Print('Configured destination: ' + bag)
    # Qui è dove vanno i tuoi comandi di trasferimento.
    UO.SetCatchBag(0)
    UO.Print('Destination reset to the normal backpack fallback')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nella prima chiamata, container=bag contiene la stringa hex serial. 0x40001234 è un esempio; è necessario sostituirlo con il proprio valore.
- Nella seconda chiamata, container=0 annulla l'assegnazione. I seguenti Grab senza un contenitore esplicito utilizzano uno zaino.
- Il ripristino si trova dopo il blocco di trasporto previsto. L'impostazione e il ripristino non restituiscono un risultato e non spostano gli elementi autonomamente.

---

[ru](API-UO-SetCatchBag) · [en](API-UO-SetCatchBag-en) · [uk](API-UO-SetCatchBag-uk) · [de](API-UO-SetCatchBag-de) · [fr](API-UO-SetCatchBag-fr) · [it](API-UO-SetCatchBag-it) · [es](API-UO-SetCatchBag-es) · [zh-tw](API-UO-SetCatchBag-zh-tw) · [ja](API-UO-SetCatchBag-ja) · [ko](API-UO-SetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.IsContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla il flag Container nel tipo grafico tiledata dell'articolo caricato.

## Sintassi esatta

```text
UO.IsContainer(ObjID:Any) -> Integer
```

## Parametri

- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target.

## Restituisce

Integer 1 - un articolo conosciuto ha l'attributo contenitore nei suoi dati graphic. Integer 0 - non esiste tale segno, l'oggetto è mobile, sconosciuto o cancellato. Questo non è il numero di cose nel contenitore, non è un segno di una gomma aperta e non è la conferma dell'accesso al contenuto.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Controlla il flag Container nel tipo grafico tiledata dell'articolo caricato.

Moduli registrati:
```text
UO.IsContainer(ObjID:Any) -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. IsContainer

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsContainer`.

Integer 1 - un articolo conosciuto ha l'attributo contenitore nei suoi dati graphic. Integer 0 - non esiste tale segno, l'oggetto è mobile, sconosciuto o cancellato. Questo non è il numero di cose nel contenitore, non è un segno di una gomma aperta e non è la conferma dell'accesso al contenuto.


## Esempi

### Controlla l'ultimo oggetto utilizzato

```vb
# Controlla l'ultimo oggetto utilizzato
#
# Controlla il flag Container nel tipo grafico tiledata dell'articolo caricato.
#
# Integer 1 - un articolo conosciuto ha l'attributo contenitore nei suoi dati graphic. Integer 0 —
# non esiste tale segno, l'oggetto è mobile, sconosciuto o cancellato. Non è il numero di cose dentro
# contenitore, non un segno di gump aperto e non la conferma dell'accesso al contenuto.

SUB Main()
    # item è lo serial dell'oggetto lastobject, non il suo type.
    # Il comando legge solo l'attributo contenitore e non lo apre.

    VAR item = UO.GetSerial('lastobject')
    IF UO.IsContainer(item) THEN
        UO.Print('Known container: ' + item)
    ELSE
        UO.Print('Not a known container')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- item è lo serial dell'oggetto lastobject, non il suo type.
- Il comando legge solo l'attributo contenitore e non lo apre.

### Seleziona il contenitore prima della ricerca

```vb
# Seleziona il contenitore prima della ricerca
#
# Controlla il flag Container nel tipo grafico tiledata dell'articolo caricato.
#
# Integer 1 - un articolo conosciuto ha l'attributo contenitore nei suoi dati graphic. Integer 0 —
# non esiste tale segno, l'oggetto è mobile, sconosciuto o cancellato. Non è il numero di cose dentro
# contenitore, non un segno di gump aperto e non la conferma dell'accesso al contenuto.

SUB Main()
    # bag deve essere selezionato in anticipo e il contenuto deve essere noto al cliente.
    # FindType riceve oro type, qualsiasi contenitore hue e serial. Un risultato vuoto non dimostra
    # che il contenitore del server è vuoto.

    VAR bag = UO.GetSerial('lasttarget')
    IF UO.IsContainer(bag) THEN
        VAR found = UO.FindType(0x0EED, -1, bag)
        UO.Print('Known gold item: ' + found)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- bag deve essere selezionato in anticipo e il contenuto deve essere noto al cliente.
- FindType riceve oro type, qualsiasi contenitore hue e serial. Un risultato vuoto non dimostra che il contenitore del server sia vuoto.

### Verifica separatamente disponibilità e classificazione

```vb
# Verifica separatamente disponibilità e classificazione
#
# Controlla il flag Container nel tipo grafico tiledata dell'articolo caricato.
#
# Integer 1 - un articolo conosciuto ha l'attributo contenitore nei suoi dati graphic. Integer 0 —
# non esiste tale segno, l'oggetto è mobile, sconosciuto o cancellato. Non è il numero di cose dentro
# contenitore, non un segno di gump aperto e non la conferma dell'accesso al contenuto.

SUB Main()
    # Exists e IsContainer rispondono a domande diverse sullo stesso serial.
    # Se tiledata non è idoneo o non è ancora disponibile, la classificazione potrebbe differire da quella prevista; no
    # usatelo come controllo per i diritti sul petto.

    VAR bag = UO.GetSerial('backpack')
    VAR exists = UO.Exists(bag)
    VAR container = UO.IsContainer(bag)
    UO.Print('Loaded: ' + STR(exists))
    UO.Print('Container flag: ' + STR(container))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Exists e IsContainer rispondono a domande diverse sullo stesso serial.
- Se tiledata non è idoneo o non è ancora disponibile, la classificazione potrebbe differire da quella prevista; non usarlo come controllo per i diritti del torace.

---

[ru](API-UO-IsContainer) · [en](API-UO-IsContainer-en) · [uk](API-UO-IsContainer-uk) · [de](API-UO-IsContainer-de) · [fr](API-UO-IsContainer-fr) · [it](API-UO-IsContainer-it) · [es](API-UO-IsContainer-es) · [zh-tw](API-UO-IsContainer-zh-tw) · [ja](API-UO-IsContainer-ja) · [ko](API-UO-IsContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

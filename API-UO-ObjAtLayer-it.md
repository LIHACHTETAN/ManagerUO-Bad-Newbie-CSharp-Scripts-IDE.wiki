# UO.ObjAtLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trova un oggetto nel livello specificato dell'equipaggiamento del tuo personaggio.

## Sintassi esatta

```text
UO.ObjAtLayer(LayerType:Any) -> Integer
UO.ObjAtLayer(layer:String) -> Any
```

## Parametri

- `layer` — Un argomento obbligatorio: numero di livello 1..29 o un nome di stringa dall'elenco seguente. Il numero 0 e il nome Invalid danno 0. Le maiuscole e gli spazi finali del nome vengono ignorati. Un nome di stringa sconosciuto provoca un errore di script; la stringa numerica "1" non sostituisce il numero 1.
- `LayerType` — Un argomento obbligatorio: numero di livello 1..29 o un nome di stringa dall'elenco seguente. Il numero 0 e il nome Invalid danno 0. Le maiuscole e gli spazi finali del nome vengono ignorati. Un nome di stringa sconosciuto provoca un errore di script; la stringa numerica "1" non sostituisce il numero 1.

## Restituisce

Il formato numerico restituisce Integer - serial per l'articolo o 0 per un livello vuoto/non valido. La forma stringa restituisce String nella forma "0x40001001" se l'elemento viene trovato, altrimenti Integer 0. Questo è il codice ID dell'articolo, non il numero dello strato, graphic/type o la quantità. I metadati del modulo stringa Any riflettono due possibili tipi di risultati.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- È in corso il controllo dei dati dell'attrezzatura self. Il team non apre la borsa, non indossa l'oggetto né invia una richiesta di ispezione.
- I numeri esterni a 1..29 danno 0 senza conversione modulo in 256; ad esempio, 257 non può selezionare la mano destra.
- Tutti i livelli numerici e i nomi di stringa supportati:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ObjAtLayer

Trova un oggetto nel livello specificato dell'equipaggiamento del tuo personaggio.

Moduli registrati:
```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
public InjectionValue ObjAtLayer(string layer)
        {
            var id = bridge.ObjAtLayer(ConvertLayer(layer));
            if (id == 0)
                return InjectionValue.Zero;

            return new InjectionValue("0x" + id.ToString("X8"));
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ObjAtLayer`.

#### 2. ExecuteClientApiCompatibility

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
case "objatlayer":
                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String
                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 3. GetObject

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

È in corso il controllo dei dati dell'apparecchiatura self. Il team non apre la borsa, non indossa l'oggetto né invia una richiesta di ispezione.

Frammento testato C#:
```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetObject`.

#### 4. GetObject

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

I numeri esterni a 1..29 danno 0 senza conversione modulo in 256; ad esempio, 257 non può selezionare la mano destra.

Frammento testato C#:
```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetObject`.

#### 5. GetObject

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Tutti i livelli numerici e i nomi di stringa supportati:

Frammento testato C#:
```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetObject`.

#### 6. GetObject

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.

Frammento testato C#:
```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; funzione `GetObject`.

#### 7. ObjAtLayer

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.

Frammento testato C#:
```csharp
public int ObjAtLayer(int layer) => Invoke(() =>
            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank
                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)
                : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ObjAtLayer`.

Il formato numerico restituisce Integer - serial per l'articolo o 0 per un livello vuoto/non valido. La forma stringa restituisce String nella forma "0x40001001" se l'elemento viene trovato, altrimenti Integer 0. Questo è il codice ID dell'articolo, non il numero dello strato, graphic/type o la quantità. I metadati del modulo stringa Any riflettono due possibili tipi di risultati.


## Esempi

### Elemento a destra per nome del livello

```vb
# Elemento a destra per nome del livello
#
# Trova un oggetto nel livello specificato dell'equipaggiamento del tuo personaggio.
#
# Il formato numerico restituisce Integer - serial per l'articolo o 0 per un livello vuoto/non valido.
# La forma stringa restituisce String nella forma "0x40001001" se l'elemento viene trovato, altrimenti Integer 0. Questo
# ID dell'articolo, non il numero dello strato, graphic/type o la quantità. Modulo stringa Any dei metadati
# riflettono due possibili tipi di risultati.

SUB Main()
    # Rhand seleziona il livello 1. In caso di successo, hand - stringa hex; se assente, il numero 0.
    # STR consente di visualizzare entrambi i tipi possibili. Il risultato non può essere confuso con le armi graphic.

    VAR hand = UO.ObjAtLayer('Rhand')
    IF hand <> 0 THEN
        UO.Print('Right hand serial: ' + STR(hand))
    ELSE
        UO.Print('Right hand is empty or unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rhand seleziona il livello 1. In caso di successo, hand - stringa hex; se assente, il numero 0.
- STR consente di visualizzare entrambi i tipi possibili. Il risultato non può essere confuso con le armi graphic.

### Livello numerico e proprietà dell'oggetto

```vb
# Livello numerico e proprietà dell'oggetto
#
# Trova un oggetto nel livello specificato dell'equipaggiamento del tuo personaggio.
#
# Il formato numerico restituisce Integer - serial per l'articolo o 0 per un livello vuoto/non valido.
# La forma stringa restituisce String nella forma "0x40001001" se l'elemento viene trovato, altrimenti Integer 0. Questo
# ID dell'articolo, non il numero dello strato, graphic/type o la quantità. Modulo stringa Any dei metadati
# riflettono due possibili tipi di risultati.

SUB Main()
    # Il numero 2 seleziona TwoHanded. Questo modulo restituisce sempre Integer.
    # Exists verifica che le proprietà dell'articolo possano essere lette. GetGraphic restituisce un file separato
    # type.

    VAR item = UO.ObjAtLayer(2)
    IF UO.Exists(item) THEN
        UO.Print('Two-handed layer serial: ' + STR(item))
        UO.Print('Graphic: ' + UO.GetGraphic(item))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il numero 2 seleziona TwoHanded. Questo modulo restituisce sempre Integer.
- Exists verifica che le proprietà dell'articolo possano essere lette. GetGraphic restituisce uno type separato.

### Prendi lo zaino e verifica la presenza di livelli non validi

```vb
# Prendi lo zaino e verifica la presenza di livelli non validi
#
# Trova un oggetto nel livello specificato dell'equipaggiamento del tuo personaggio.
#
# Il formato numerico restituisce Integer - serial per l'articolo o 0 per un livello vuoto/non valido.
# La forma stringa restituisce String nella forma "0x40001001" se l'elemento viene trovato, altrimenti Integer 0. Questo
# ID dell'articolo, non il numero dello strato, graphic/type o la quantità. Modulo stringa Any dei metadati
# riflettono due possibili tipi di risultati.

SUB Main()
    # 21 - strato Backpack; risultato 0 è possibile prima di caricare l'attrezzatura.
    # 257 è fuori dalla lista e dà sempre 0. Questa non è una designazione alternativa per lo strato 1.

    VAR bag = UO.ObjAtLayer(21)
    VAR invalid = UO.ObjAtLayer(257)
    UO.Print('Backpack serial: ' + STR(bag))
    UO.Print('Invalid layer: ' + STR(invalid))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 21 - strato Backpack; risultato 0 è possibile prima di caricare l'attrezzatura.
- 257 è fuori dalla lista e dà sempre 0. Questa non è una designazione alternativa per lo strato 1.

---

[ru](API-UO-ObjAtLayer) · [en](API-UO-ObjAtLayer-en) · [uk](API-UO-ObjAtLayer-uk) · [de](API-UO-ObjAtLayer-de) · [fr](API-UO-ObjAtLayer-fr) · [it](API-UO-ObjAtLayer-it) · [es](API-UO-ObjAtLayer-es) · [zh-tw](API-UO-ObjAtLayer-zh-tw) · [ja](API-UO-ObjAtLayer-ja) · [ko](API-UO-ObjAtLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

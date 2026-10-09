# UO.UseFromGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cerca un oggetto del graphic indicato sul terreno/nel mondo e ne provoca immediatamente l'applicazione. Solitamente utilizzato per oggetti vicini, come l'apertura di uno zaino. Caratteristica importante di questo runtime: la ricerca si basa su FindType ed è possibile trovare anche mobile con tale body; questo non è strettamente un campione item-only. Per gli elementi con un raggio esplicito e una selezione più vicina, utilizzare UseType(..., ground, ...).

## Sintassi esatta

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```

## Parametri

- `type` — Obbligatorio graphic. Ad esempio 0x0E75 è uno zaino. Numero o stringa numerica hex; numero negativo/0xFFFF - qualsiasi graphic. Valori corporei come 0x0190 (maschio) e 0x0191 (femmina) possono selezionare mobile; non sostituirli con l'articolo type. Con questo modulo non vengono trasmessi due tipi contemporaneamente.
- `color` — hue opzionale, -1 predefinito (qualsiasi). Numero negativo/0xFFFF - qualsiasi, 0 - solo hue 0. Non ci sono altri parametri: container, distance, nearest e maxZ non vengono aggiunti a questo comando.

## Restituisce

Integer - serial del primo oggetto trovato, passato a UseObject o 0. Questo non è il numero di oggetti, non graphic e non TRUE/FALSE. L'oggetto potrebbe essere trovato, ma il server potrebbe non consentirne l'utilizzo. Controlla id <> 0 e separatamente l'effetto di gioco previsto.

## Comportamento

- Utilizza gli attuali FindDistance e FindVertical, tiene conto di Ignore. Il contenitore di ricerca è fisso come ground, il contenuto nidificato non viene attraversato. Mobiles esclude self; non esiste alcuna restrizione separata su vita/visibilità/notoriety.
- Aggiorna FindItem/FindCount/GetFoundItems con tutte le corrispondenze della ricerca, ma applica solo il primo risultato. Non è garantito quello più vicino; gli oggetti del mondo vengono controllati prima di mobiles.
- Non raccoglie un oggetto nello zaino, non muove il personaggio, non attende la risposta del server o la fine di target. Se non c'è corrispondenza, stampa un messaggio. Per eseguire la ricerca senza eseguire alcuna azione, utilizzare [UO.FindType](API-UO-FindType-it).

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. UseFromGround

Trasferisce type, color, ground=1, default range e recursive=false a bridge.FindType.

Per valori diversi da zero, serial chiama UseObject e restituisce questo serial.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseFromGround`.

#### 2. FindType

Reimposta Find*, gira intorno agli oggetti del mondo, quindi mobiles con lo stesso filtro.

Registra tutte le corrispondenze e restituisce il primo ID.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

I seguenti aiutanti modificano temporaneamente le impostazioni di ricerca e le ripristinano su Finally.


## Esempi

### Apri uno zaino di tipo standard sdraiato

```vb
# Apri uno zaino di tipo standard sdraiato
#
# Cerca un oggetto del graphic indicato sul terreno/nel mondo e ne provoca immediatamente l'applicazione. Di solito
# utilizzato per oggetti vicini, ad esempio per aprire uno zaino. Caratteristica importante
# questo runtime: la ricerca è basata su FindType e con questo body è possibile trovare anche mobile; non lo è
# campione rigorosamente item-only. Per gli elementi con un raggio esplicito e una selezione più vicina, utilizzare
# UseType(..., ground, ...).
#
# Integer - serial del primo oggetto trovato, passato a UseObject o 0. Questo non è un numero
# oggetti, non graphic e non TRUE/FALSE. L'oggetto potrebbe essere trovato, ma il server potrebbe negarlo
# applicazione. Controlla id <> 0 e separatamente l'effetto di gioco previsto.

SUB Main()
    # Solo type; qualsiasi hue. Vengono utilizzati gli attuali FindDistance/FindVertical. bag - ID prima
    # risultato, e non necessariamente quello più vicino. Il contenuto si aprirà solo se il server lo consente.

    VAR bag = UO.UseFromGround(0x0E75)
    IF bag <> 0 THEN
        UO.AddObject("ground_bag", bag)
    ELSE
        UO.Print("No loaded ground backpack matches the search settings")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Solo type; qualsiasi hue. Vengono utilizzati gli attuali FindDistance/FindVertical. bag - ID del primo risultato, e non necessariamente il più vicino. Il contenuto si aprirà solo se il server lo consente.

### Posiziona accanto uno zaino del colore desiderato alla stessa altezza

```vb
SUB Main()
    VAR oldDistance = UO.FindDistance()
    VAR oldZ = UO.FindVertical()
    TRY
        UO.FindDistance(2)
        UO.FindVertical(0)
        # 0x0044 è uno hue specifico, non una quantità o una distanza.
        VAR bag = UO.UseFromGround(0x0E75, 0x0044)
        IF bag <> 0 THEN
            UO.AddObject("colored_ground_bag", bag)
        END IF
    FINALLY
        UO.FindDistance(oldDistance)
        UO.FindVertical(oldZ)
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La ricerca è limitata a due celle e allo stesso Z. A titolo di esempio è riportato il colore 0x0044: sostituiscilo con hue del tuo articolo. Le impostazioni vengono ripristinate anche in caso di errore.

### Funzione completa con raggio di ricerca esplicito

```vb
FUNCTION OpenGroundBagWithin(radius)
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(radius)
        RETURN UO.UseFromGround(0x0E75, -1)
    FINALLY
        UO.FindDistance(previous)
    END TRY
END FUNCTION

SUB Main()
    VAR selected = OpenGroundBagWithin(2)
    IF selected <> 0 THEN
        # Rimuovere la finestra di questo zaino dopo averlo visionato, non un altro contenitore.
        WAIT(3000)
        UO.CloseClientUIWindow(3, selected)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- radius specifica FindDistance, non il terzo argomento UseFromGround. 3000 ms - tempo per visualizzare l'esempio, non conferma di apertura; tipo di finestra 3 - contenitore. I risultati di questa ricerca rimangono in Find*.

---

[ru](API-UO-UseFromGround) · [en](API-UO-UseFromGround-en) · [uk](API-UO-UseFromGround-uk) · [de](API-UO-UseFromGround-de) · [fr](API-UO-UseFromGround-fr) · [it](API-UO-UseFromGround-it) · [es](API-UO-UseFromGround-es) · [zh-tw](API-UO-UseFromGround-zh-tw) · [ja](API-UO-UseFromGround-ja) · [ko](API-UO-UseFromGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

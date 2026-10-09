# UO.GetPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il codice Item.Price noto del client per l'elemento serial.

## Sintassi esatta

```text
UO.GetPrice(ObjID:Any) -> Any
```

## Parametri

- `ObjID` — Oggetto Serial o nome supportato self/backpack/lasttarget/oggetto salvato; stringhe numeriche e stringhe 0x sono consentite da runtime.

## Restituisce

Integer - Conversione unchecked di uint Item.Price in int. L'elemento mancante dà 0; i prezzi superiori a 2147483647 vengono visualizzati come int negativi.

## Comportamento

- Il team non richiede una proposta al fornitore. Il valore dipende dai dati precedentemente ricevuti dal client. Zero può indicare un prezzo sconosciuto/zero o l'assenza di un articolo; per verificare l'oggetto utilizzare Exists.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge il codice Item.Price noto del client per l'elemento serial. In questa fase vengono chiamati `GetPrice`. Il team non richiede una proposta al fornitore. Il valore dipende dai dati precedentemente ricevuti dal client. Zero può indicare un prezzo sconosciuto/zero o l'assenza di un articolo; per verificare l'oggetto utilizzare Exists.

```csharp
case "getprice":
                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetPrice

Il metodo `GetPrice` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetPrice`.

Risultato del comando esterno: Integer - Conversione unchecked di uint Item.Price in int. L'elemento mancante dà 0; i prezzi superiori a 2147483647 vengono visualizzati come int negativi.


## Esempi

### Prezzo dell'articolo selezionato

```vb
# Prezzo dell'articolo selezionato
#
# Legge il codice Item.Price noto del client per l'elemento serial.
#
# Integer - Conversione unchecked di uint Item.Price in int. L'elemento mancante dà 0; i prezzi
# superiori a 2147483647 vengono visualizzati come int negativi.

SUB Main()
    # Il risultato viene memorizzato nella cache Item.Price.

    # Il risultato viene memorizzato nella cache Item.Price.
    VAR item = UO.LastTarget()
    IF UO.Exists(item) THEN
        VAR price = UO.GetPrice(item)
        UO.Print(STR(price))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il risultato viene memorizzato nella cache Item.Price.

### Zero serial

```vb
# Zero serial
#
# Legge il codice Item.Price noto del client per l'elemento serial.
#
# Integer - Conversione unchecked di uint Item.Price in int. L'elemento mancante dà 0; i prezzi
# superiori a 2147483647 vengono visualizzati come int negativi.

SUB Main()
    # L'elemento mancante dà 0.

    # L'elemento mancante dà 0.
    VAR price = UO.GetPrice(0)
    UO.Print(STR(price))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'elemento mancante dà 0.

### Istantanea dei prezzi

```vb
# Istantanea dei prezzi
#
# Legge il codice Item.Price noto del client per l'elemento serial.
#
# Integer - Conversione unchecked di uint Item.Price in int. L'elemento mancante dà 0; i prezzi
# superiori a 2147483647 vengono visualizzati come int negativi.

SUB Main()
    # Solo una nuova chiamata rilegge il modello; la pausa in sé non chiede prezzo.

    # Solo una nuova chiamata rilegge il modello; la pausa in sé non chiede prezzo.
    VAR item = UO.LastTarget()
    VAR before = UO.GetPrice(item)
    WAIT(500)
    VAR after = UO.GetPrice(item)
    UO.Print(STR(before)+' '+STR(after))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Solo una nuova chiamata rilegge il modello; la pausa in sé non chiede prezzo.

---

[ru](API-UO-GetPrice) · [en](API-UO-GetPrice-en) · [uk](API-UO-GetPrice-uk) · [de](API-UO-GetPrice-de) · [fr](API-UO-GetPrice-fr) · [it](API-UO-GetPrice-it) · [es](API-UO-GetPrice-es) · [zh-tw](API-UO-GetPrice-zh-tw) · [ja](API-UO-GetPrice-ja) · [ko](API-UO-GetPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

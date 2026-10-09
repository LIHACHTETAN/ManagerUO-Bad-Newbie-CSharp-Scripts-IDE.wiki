# MemoryStream

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Crea un flusso binario vuoto in memoria per istruzioni compatibili, come HTTP_Get(URL,stream).

## Sintassi esatta

```text
MemoryStream() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Object MemoryStream, non Array e non una stringa. I suoi metodi: Length()/Position() restituiscono la dimensione/posizione Integer in byte; ReadByte() - 0..255 o -1 alla fine; ToArray() - Array Integer-byte. Clear(), Rewind(), SaveToFile(fileName) restituiscono Unit.

## Comportamento

- Non ci sono parametri del costruttore. Clear ripristina lunghezza e posizione; Rewind posiziona una posizione su 0; ReadByte lo avanza di un byte in caso di successo.
- ToArray crea una copia di tutti i byte indipendentemente dalla posizione di lettura. SaveToFile(fileName) scrive completamente questi byte nel file specificato, sostituendo il contenuto precedente. La cartella principale deve esistere.
- Due MemoryStream() separati sono oggetti diversi anche con gli stessi byte. L'assegnazione a una seconda variabile preserva un riferimento allo stesso oggetto.

### Funzioni interne: parametri, stato e effettiva implementazione

Vengono analizzate la creazione di MemoryStream e le successive operazioni degli esempi. Il costruttore crea un flusso vuoto; WriteLn e ReadNumber vengono quindi richiamati esplicitamente sull'oggetto.

#### 1. MemoryStream

Crea un flusso binario vuoto in memoria per istruzioni compatibili, come HTTP_Get(URL,stream). Non ci sono parametri del costruttore. Clear reimposta lunghezza e posizione; Rewind posiziona una posizione su 0; ReadByte lo avanza di un byte in caso di successo. ToArray crea una copia di tutti i byte indipendentemente dalla posizione di lettura. SaveToFile(fileName) scrive completamente questi byte nel file specificato, sostituendo il contenuto precedente. La cartella principale deve esistere. Due MemoryStream() separati sono oggetti diversi anche con gli stessi byte. L'assegnazione a una seconda variabile preserva un riferimento allo stesso oggetto.

```csharp
public InjectionValue MemoryStream() => new InjectionValue(new MemoryStreamObject());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `MemoryStream`.

#### 2. MemoryStreamObject

Il metodo `MemoryStreamObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal MemoryStreamObject() : base("MemoryStream")
        {
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Length", (Func<int>)Length));
            Register(new NativeSubrutineDefinition("Position", (Func<int>)Position));
            Register(new NativeSubrutineDefinition("Rewind", (Action)Rewind));
            Register(new NativeSubrutineDefinition("ReadByte", (Func<int>)ReadByte));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue>)ToArray));
            Register(new NativeSubrutineDefinition("SaveToFile", (Action<string>)SaveToFile));
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs`; funzione `MemoryStreamObject`.

Il risultato del comando esterno è Object MemoryStream, non Array e non una stringa. I suoi metodi: Length()/Position() restituiscono la dimensione/posizione Integer in byte; ReadByte() - 0..255 o -1 alla fine; ToArray() - Array Integer-byte. Clear(), Rewind(), SaveToFile(fileName) restituiscono Unit.


## Esempi

### Controlla il flusso vuoto

```vb
# Controlla il flusso vuoto
#
# Crea un flusso binario vuoto in memoria per istruzioni compatibili, come HTTP_Get(URL,stream).
#
# Object MemoryStream, non Array e non una stringa. I suoi metodi: Length()/Position()
# restituiscono la dimensione/posizione Integer in byte; ReadByte() - 0..255 o -1 alla fine;
# ToArray() - Array Integer-byte. Clear(), Rewind(), SaveToFile(fileName) restituiscono Unit.

SUB Main()
    # Non ci sono argomenti; il nuovo flusso è vuoto.
    # Length() dà 0, ReadByte() dà -1. -1 non è un byte valido.

    # Non ci sono argomenti; il nuovo flusso è vuoto.
    VAR stream = MemoryStream()
    UO.Print(STR(stream.Length()))
    UO.Print(STR(stream.ReadByte()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti; il nuovo flusso è vuoto.
- Length() dà 0, ReadByte() dà -1. -1 non è un byte valido.

### Ottieni dati binari da HTTP

```vb
# Ottieni dati binari da HTTP
#
# Crea un flusso binario vuoto in memoria per istruzioni compatibili, come HTTP_Get(URL,stream).
#
# Object MemoryStream, non Array e non una stringa. I suoi metodi: Length()/Position()
# restituiscono la dimensione/posizione Integer in byte; ReadByte() - 0..255 o -1 alla fine;
# ToArray() - Array Integer-byte. Clear(), Rewind(), SaveToFile(fileName) restituiscono Unit.

SUB Main()
    # HTTP_Get riceve URL e l'oggetto stream. Usa il tuo URL desiderato; Quando viene eseguito,
    # questo esempio accede alla rete.
    # ToArray restituisce una copia dei byte, non il testo decodificato. La dimensione di 0 non
    # conferma di per sé una risposta HTTP riuscita; prendere in considerazione il contratto
    # HTTP_Get.

    # HTTP_Get riceve URL e l'oggetto stream. Usa il tuo URL desiderato; Quando viene eseguito, questo esempio accede alla rete.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    VAR bytes = stream.ToArray()
    UO.Print('Downloaded bytes: ' + STR(GetArrayLength(bytes)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- HTTP_Get riceve URL e l'oggetto stream. Usa il tuo URL desiderato; Quando viene eseguito, questo esempio accede alla rete.
- ToArray restituisce una copia dei byte, non il testo decodificato. La dimensione di 0 non conferma di per sé una risposta HTTP riuscita; prendere in considerazione il contratto HTTP_Get.

### Rileggere il primo byte e poi cancellare

```vb
# Rileggere il primo byte e poi cancellare
#
# Crea un flusso binario vuoto in memoria per istruzioni compatibili, come HTTP_Get(URL,stream).
#
# Object MemoryStream, non Array e non una stringa. I suoi metodi: Length()/Position()
# restituiscono la dimensione/posizione Integer in byte; ReadByte() - 0..255 o -1 alla fine;
# ToArray() - Array Integer-byte. Clear(), Rewind(), SaveToFile(fileName) restituiscono Unit.

SUB Main()
    # Dopo HTTP_Get, prima della lettura viene verificata la presenza dei byte. Rewind riporta la
    # posizione all'inizio.
    # Le due letture del primo byte sono le stesse; Clear cancella tutti i dati del flusso alla
    # fine. L'oggetto stesso rimane disponibile per la richiesta successiva.

    # Dopo HTTP_Get, prima della lettura viene verificata la presenza dei byte. Rewind riporta la posizione all'inizio.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    IF stream.Length() > 0 THEN
        VAR first = stream.ReadByte()
        stream.Rewind()
        UO.Print(STR(first = stream.ReadByte()))
    END IF
    stream.Clear()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Dopo HTTP_Get, prima della lettura viene verificata la presenza dei byte. Rewind riporta la posizione all'inizio.
- Le due letture del primo byte sono le stesse; Clear cancella tutti i dati del flusso alla fine. L'oggetto stesso rimane disponibile per la richiesta successiva.

---

[ru](API-MemoryStream) · [en](API-MemoryStream-en) · [uk](API-MemoryStream-uk) · [de](API-MemoryStream-de) · [fr](API-MemoryStream-fr) · [it](API-MemoryStream-it) · [es](API-MemoryStream-es) · [zh-tw](API-MemoryStream-zh-tw) · [ja](API-MemoryStream-ja) · [ko](API-MemoryStream-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

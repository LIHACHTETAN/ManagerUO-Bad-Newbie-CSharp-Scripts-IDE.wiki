# UO.CharTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il titolo del personaggio.

## Sintassi esatta

```text
UO.CharTitle() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

String è un titolo noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o nessun oggetto. Questo non è serial e non è il percorso del profilo. Il nome/titolo del gioco non è tradotto secondo la lingua IDE.

## Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge il titolo del personaggio. I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate. Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

```csharp
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Risultato del team esterno: String è un titolo noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o nessun oggetto. Questo non è serial e non è il percorso del profilo. Il nome/titolo del gioco non è tradotto secondo la lingua IDE.


## Esempi

### Mostra il testo dopo il login

```vb
# Mostra il testo dopo il login
#
# Legge il titolo del personaggio.
#
# String è un titolo noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o
# nessun oggetto. Questo non è serial e non è il percorso del profilo. Il nome/titolo del gioco
# non è tradotto secondo la lingua IDE.

SUB Main()
    # Non ci sono parametri: leggi self.
    # La stringa vuota viene gestita in modo esplicito; questo non è il testo "0".

    # Non ci sono parametri: leggi self.
    VAR text = UO.CharTitle()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri: leggi self.
- La stringa vuota viene gestita in modo esplicito; questo non è il testo "0".

### Aggiungi testo al messaggio di registro

```vb
# Aggiungi testo al messaggio di registro
#
# Legge il titolo del personaggio.
#
# String è un titolo noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o
# nessun oggetto. Questo non è serial e non è il percorso del profilo. Il nome/titolo del gioco
# non è tradotto secondo la lingua IDE.

SUB Main()
    # Il tuo carattere viene letto, il valore viene memorizzato come una riga.
    # L'operatore + unisce le stringhe; STR non è necessario per questo risultato.

    # Il tuo carattere viene letto, il valore viene memorizzato come una riga.
    VAR text = UO.CharTitle()
    UO.Print('Player титул: ' + text)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il tuo carattere viene letto, il valore viene memorizzato come una riga.
- L'operatore + unisce le stringhe; STR non è necessario per questo risultato.

### Confronta due foto

```vb
# Confronta due foto
#
# Legge il titolo del personaggio.
#
# String è un titolo noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o
# nessun oggetto. Questo non è serial e non è il percorso del profilo. Il nome/titolo del gioco
# non è tradotto secondo la lingua IDE.

SUB Main()
    # Entrambi i bandi si riferiscono a self; WAIT imposta la pausa 1000 ms.
    # La differenza potrebbe significare aggiornare i dati o lasciare il mondo. L'esempio non
    # modifica il nome o il titolo.

    # Entrambi i bandi si riferiscono a self; WAIT imposta la pausa 1000 ms.
    VAR previous = UO.CharTitle()
    WAIT(1000)
    VAR current = UO.CharTitle()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Entrambi i bandi si riferiscono a self; WAIT imposta la pausa 1000 ms.
- La differenza potrebbe significare aggiornare i dati o lasciare il mondo. L'esempio non modifica il nome o il titolo.

---

[ru](API-UO-CharTitle) · [en](API-UO-CharTitle-en) · [uk](API-UO-CharTitle-uk) · [de](API-UO-CharTitle-de) · [fr](API-UO-CharTitle-fr) · [it](API-UO-CharTitle-it) · [es](API-UO-CharTitle-es) · [zh-tw](API-UO-CharTitle-zh-tw) · [ja](API-UO-CharTitle-ja) · [ko](API-UO-CharTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

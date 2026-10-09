# UO.CharName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il nome del personaggio.

## Sintassi esatta

```text
UO.CharName() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

String è un nome noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o nessun oggetto. Questo non è serial e non è il percorso del profilo. Il nome/titolo del gioco non è tradotto secondo la lingua IDE.

## Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge il nome del personaggio. In questa fase vengono chiamati `GetName`. I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate. Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

```csharp
case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetName

Il metodo `GetName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetName`.

Risultato del comando esterno: String è un nome noto al client. Una stringa vuota indica un valore vuoto/sconosciuto o nessun oggetto. Questo non è serial e non è il percorso del profilo. Il nome/titolo del gioco non è tradotto secondo la lingua IDE.


## Esempi

### Mostra il testo dopo il login

```vb
# Mostra il testo dopo il login
#
# Legge il nome del personaggio.
#
# String è un nome noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o
# nessun oggetto. Questo non è serial e non è il percorso del profilo. Il nome/titolo del gioco
# non è tradotto secondo la lingua IDE.

SUB Main()
    # Non ci sono parametri: leggi self.
    # La stringa vuota viene gestita in modo esplicito; questo non è il testo "0".

    # Non ci sono parametri: leggi self.
    VAR text = UO.CharName()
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
# Legge il nome del personaggio.
#
# String è un nome noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o
# nessun oggetto. Questo non è serial e non è il percorso del profilo. Il nome/titolo del gioco
# non è tradotto secondo la lingua IDE.

SUB Main()
    # Il tuo carattere viene letto, il valore viene memorizzato come una riga.
    # L'operatore + unisce le stringhe; STR non è necessario per questo risultato.

    # Il tuo carattere viene letto, il valore viene memorizzato come una riga.
    VAR text = UO.CharName()
    UO.Print('Player имя: ' + text)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il tuo carattere viene letto, il valore viene memorizzato come una riga.
- L'operatore + unisce le stringhe; STR non è necessario per questo risultato.

### Confronta due foto

```vb
# Confronta due foto
#
# Legge il nome del personaggio.
#
# String è un nome noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o
# nessun oggetto. Questo non è serial e non è il percorso del profilo. Il nome/titolo del gioco
# non è tradotto secondo la lingua IDE.

SUB Main()
    # Entrambi i bandi si riferiscono a self; WAIT imposta la pausa 1000 ms.
    # La differenza potrebbe significare aggiornare i dati o lasciare il mondo. L'esempio non
    # modifica il nome o il titolo.

    # Entrambi i bandi si riferiscono a self; WAIT imposta la pausa 1000 ms.
    VAR previous = UO.CharName()
    WAIT(1000)
    VAR current = UO.CharName()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Entrambi i bandi si riferiscono a self; WAIT imposta la pausa 1000 ms.
- La differenza potrebbe significare aggiornare i dati o lasciare il mondo. L'esempio non modifica il nome o il titolo.

---

[ru](API-UO-CharName) · [en](API-UO-CharName-en) · [uk](API-UO-CharName-uk) · [de](API-UO-CharName-de) · [fr](API-UO-CharName-fr) · [it](API-UO-CharName-it) · [es](API-UO-CharName-es) · [zh-tw](API-UO-CharName-zh-tw) · [ja](API-UO-CharName-ja) · [ko](API-UO-CharName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.GetClilocByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Traduce il modello cliloc dai file di gioco e sostituisce i parametri passati.

## Sintassi esatta

```text
UO.GetClilocByID(ClilocID:Any, Params:Any) -> Any
```

## Parametri

- `ClilocID` — Integer obbligatorio è lo ID del messaggio localizzato, non lo serial dell'oggetto e non lo graphic. Ad esempio, il numero da row[0] risulta GetTooltipRec.
- `Params` — Sostituzioni Array<String> obbligatorie nell'ordine ~1_...~, ~2_...~. È consentito un valore scalare: diventa un array di una stringa. Per un modello senza parametri, puoi passare una stringa vuota. L'elemento #number si riferisce ad un altro cliloc. Gli elementi vengono convertiti in stringhe; È preferibile passare le stringhe in modo esplicito.

## Restituisce

String - modello tradotto con sostituzioni da Params. Se non è presente alcun caricatore cliloc, viene restituita una stringa vuota. Se ID è sconosciuto, lo ClilocLoader caricato restituisce il testo diagnostico MegaCliloc: missing con questo numero e parametri sostituiti. Non restituisce cliloc ID o un segno di successo.

## Comportamento

- Legge i file di gioco e non invia una richiesta di rete. Params sono collegati da linguette e trasmessi a ClilocLoader. La funzione esterna DWScript ha una forma aggiuntiva senza Params; in questa registrazione BASIC sono richiesti entrambi gli argomenti.
- Per le proprietà dell'oggetto, prima GetTooltipRec(ObjID): il numero del messaggio e l'oggetto sono diversi ID. Per il testo completo di tutte le proprietà, utilizzare GetTooltip(ObjID).
- Directory principale: 

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Traduce il modello cliloc dai file di gioco e sostituisce i parametri passati. In questa fase vengono chiamati `GetClilocById`. Legge i file di gioco e non invia una richiesta di rete. Params sono collegati tramite linguette e trasmessi a ClilocLoader. La funzione esterna DWScript ha una forma aggiuntiva senza Params; in questa registrazione BASIC sono richiesti entrambi gli argomenti. Per le proprietà dell'oggetto, prima GetTooltipRec(ObjID): il numero del messaggio e l'oggetto sono diversi ID. Per il testo completo di tutte le proprietà, utilizzare GetTooltip(ObjID). Riferimento principale: 

```csharp
case "getclilocbyid":
                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetClilocById

Il metodo `GetClilocById` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetClilocById`.

Risultato del comando esterno: String - modello tradotto con sostituzioni da Params. Se non è presente alcun caricatore cliloc, viene restituita una stringa vuota. Se ID è sconosciuto, lo ClilocLoader caricato restituisce il testo diagnostico MegaCliloc: missing con questo numero e parametri sostituiti. Non restituisce cliloc ID o un segno di successo.


## Esempi

### Modello senza caratteri jolly

```vb
# Modello senza caratteri jolly
#
# Traduce il modello cliloc dai file di gioco e sostituisce i parametri passati.
#
# String - modello tradotto con sostituzioni da Params. Se non è presente alcun caricatore
# cliloc, viene restituita una stringa vuota. Se ID è sconosciuto, lo ClilocLoader caricato
# restituisce il testo diagnostico MegaCliloc: missing con questo numero e parametri sostituiti.
# Non restituisce cliloc ID o un segno di successo.

SUB Main()
    # ClilocID=1042971 - numero di esempio; sostituisci con quello che ti serve. Params è la stringa
    # vuota passata come unico valore vuoto.
    # Per un modello senza contrassegni jolly, un parametro vuoto non modifica il testo. Se il
    # modello prevede dati, passare un array come nell'esempio seguente.

    # ClilocID=1042971 - numero di esempio; sostituisci con quello che ti serve. Params è la stringa vuota passata come unico valore vuoto.
    VAR text = UO.GetClilocByID(1042971, '')
    UO.Print(text)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ClilocID=1042971 - numero di esempio; sostituisci con quello che ti serve. Params è la stringa vuota passata come unico valore vuoto.
- Per un modello senza contrassegni jolly, un parametro vuoto non modifica il testo. Se il modello prevede dati, passare un array come nell'esempio seguente.

### Passa due valori

```vb
# Passa due valori
#
# Traduce il modello cliloc dai file di gioco e sostituisce i parametri passati.
#
# String - modello tradotto con sostituzioni da Params. Se non è presente alcun caricatore
# cliloc, viene restituita una stringa vuota. Se ID è sconosciuto, lo ClilocLoader caricato
# restituisce il testo diagnostico MegaCliloc: missing con questo numero e parametri sostituiti.
# Non restituisce cliloc ID o un segno di successo.

SUB Main()
    # ClilocID=1042971 è un esempio di modello. args[0] e args[1] occupano le posizioni del primo e
    # del secondo parametro.
    # L'indice DIM[1] crea due elementi: da 0 a 1. Utilizzare un modello ID che prevede parametri
    # appropriati.

    # ClilocID=1042971 è un esempio di modello. args[0] e args[1] occupano le posizioni del primo e del secondo parametro.
    DIM args[1]
    args[0] = 'iron'
    args[1] = 'ingot'
    UO.Print(UO.GetClilocByID(1042971, args))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ClilocID=1042971 è un esempio di modello. args[0] e args[1] occupano le posizioni del primo e del secondo parametro.
- L'indice DIM[1] crea due elementi: da 0 a 1. Utilizzare un modello ID che prevede parametri appropriati.

### Traduci prima proprietà immobiliare

```vb
# Traduci prima proprietà immobiliare
#
# Traduce il modello cliloc dai file di gioco e sostituisce i parametri passati.
#
# String - modello tradotto con sostituzioni da Params. Se non è presente alcun caricatore
# cliloc, viene restituita una stringa vuota. Se ID è sconosciuto, lo ClilocLoader caricato
# restituisce il testo diagnostico MegaCliloc: missing con questo numero e parametri sostituiti.
# Non restituisce cliloc ID o un segno di successo.

SUB Main()
    # Il primo argomento è la proprietà clilocID; il secondo è il suo array finito Params.
    # Viene verificata la presenza di almeno un record. Tutti i parametri vengono ricevuti dal
    # server e trasmessi insieme al relativo ID.

    # Il primo argomento è la proprietà clilocID; il secondo è il suo array finito Params.
    VAR rows = UO.GetTooltipRec('lasttarget')
    IF GetArrayLength(rows) > 0 THEN
        VAR row = rows[0]
        UO.Print(UO.GetClilocByID(row[0], row[1]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il primo argomento è la proprietà clilocID; il secondo è il suo array finito Params.
- Viene verificata la presenza di almeno un record. Tutti i parametri vengono ricevuti dal server e trasmessi insieme al relativo ID.

---

[ru](API-UO-GetClilocByID) · [en](API-UO-GetClilocByID-en) · [uk](API-UO-GetClilocByID-uk) · [de](API-UO-GetClilocByID-de) · [fr](API-UO-GetClilocByID-fr) · [it](API-UO-GetClilocByID-it) · [es](API-UO-GetClilocByID-es) · [zh-tw](API-UO-GetClilocByID-zh-tw) · [ja](API-UO-GetClilocByID-ja) · [ko](API-UO-GetClilocByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

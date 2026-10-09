# UO.GetAltName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.

## Sintassi esatta

```text
UO.GetAltName(ObjID:Any) -> Any
```

## Parametri

- `ObjID` — Obbligatorio oggetto serial/ID, non type e non cliloc. Sono consentiti Integer, stringa decimale/hex, self, backpack, lasttarget, finditem o il nome AddObject. 0 significa nessun oggetto.

## Restituisce

String: testo del campo Title di Mobile. Stringa vuota se il titolo è sconosciuto, l'oggetto non è un carattere o manca ID. Non è serial, né un nome completo, né una serie di proprietà. GetAltName utilizza lo stesso campo di GetTitle.

## Comportamento

- La chiamata stessa legge i dati locali, non attende il server e non invia un solo clic. Per richiedere un nome/titolo, utilizzare ClickOnObject separatamente; la risposta arriva in modo asincrono.
- Per un carattere esistente è accettabile anche una stringa vuota. Il controllo Exists risponde ad un'altra domanda: se l'oggetto è caricato.
- Directory principale:  In questa implementazione, il nome alternativo viene mappato nel campo Title del personaggio.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome. In questa fase vengono chiamati `GetAltName`. La chiamata stessa legge i dati locali, non attende il server e non invia un solo clic. Per richiedere un nome/titolo, utilizzare ClickOnObject separatamente; la risposta arriva in modo asincrono. Per un carattere esistente è accettabile anche una stringa vuota. Il controllo Exists risponde ad un'altra domanda: se l'oggetto è caricato. Directory principale:  In questa implementazione, il nome alternativo viene mappato nel campo Title del personaggio.

```csharp
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetAltName

Il metodo `GetAltName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetAltName(int id) => GetTitle(id);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetAltName`.

Risultato del comando esterno: String - testo del campo Title di Mobile. Stringa vuota se il titolo è sconosciuto, l'oggetto non è un carattere o manca ID. Non è serial, né un nome completo, né una serie di proprietà. GetAltName utilizza lo stesso campo di GetTitle.


## Esempi

### Il titolo del tuo personaggio

```vb
# Il titolo del tuo personaggio
#
# Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.
#
# String: testo del campo Title di Mobile. Stringa vuota se il titolo è sconosciuto, l'oggetto
# non è un carattere o manca ID. Non è serial, né un nome completo, né una serie di proprietà.
# GetAltName utilizza lo stesso campo di GetTitle.

SUB Main()
    # ObjID=self è il carattere del cliente corrente.
    # title contiene solo il titolo; un campo vuoto non significa un errore di script.

    # ObjID=self è il carattere del cliente corrente.
    VAR title = UO.GetAltName('self')
    UO.Print(title)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjID=self è il carattere del cliente corrente.
- title contiene solo il titolo; un campo vuoto non significa un errore di script.

### Controlla il carattere selezionato

```vb
# Controlla il carattere selezionato
#
# Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.
#
# String: testo del campo Title di Mobile. Stringa vuota se il titolo è sconosciuto, l'oggetto
# non è un carattere o manca ID. Non è serial, né un nome completo, né una serie di proprietà.
# GetAltName utilizza lo stesso campo di GetTitle.

SUB Main()
    # ObjID=id — serial dell'ultimo bersaglio. GetName e il titolo vengono letti separatamente.
    # La destinazione dell'elemento non ha un campo Title e fornirà una stringa vuota.

    # ObjID=id — serial dell'ultimo bersaglio. GetName e il titolo vengono letti separatamente.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetAltName(id)
        IF title <> '' THEN
            UO.Print(UO.GetName(id) + ' ' + title)
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjID=id — serial dell'ultimo bersaglio. GetName e il titolo vengono letti separatamente.
- La destinazione dell'elemento non ha un campo Title e fornirà una stringa vuota.

### Richiedi il nome prima di leggere

```vb
# Richiedi il nome prima di leggere
#
# Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.
#
# String: testo del campo Title di Mobile. Stringa vuota se il titolo è sconosciuto, l'oggetto
# non è un carattere o manca ID. Non è serial, né un nome completo, né una serie di proprietà.
# GetAltName utilizza lo stesso campo di GetTitle.

SUB Main()
    # 350 — esempio di pausa in millisecondi dopo un singolo clic; questo non è il parametro getter.
    # Il server potrebbe rispondere più tardi o non trasferire il titolo. Conserva la gestione della
    # stringa vuota.

    # 350 — esempio di pausa in millisecondi dopo un singolo clic; questo non è il parametro getter.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetAltName(id))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 350 — esempio di pausa in millisecondi dopo un singolo clic; questo non è il parametro getter.
- Il server potrebbe rispondere più tardi o non trasferire il titolo. Conserva la gestione della stringa vuota.

---

[ru](API-UO-GetAltName) · [en](API-UO-GetAltName-en) · [uk](API-UO-GetAltName-uk) · [de](API-UO-GetAltName-de) · [fr](API-UO-GetAltName-fr) · [it](API-UO-GetAltName-it) · [es](API-UO-GetAltName-es) · [zh-tw](API-UO-GetAltName-zh-tw) · [ja](API-UO-GetAltName-ja) · [ko](API-UO-GetAltName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.GetTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.

## Sintassi esatta

```text
UO.GetTitle(ObjID:Any) -> Any
```

## Parametri

- `ObjID` — Obbligatorio oggetto serial/ID, non type e non cliloc. Sono consentiti Integer, stringa decimale/hex, self, backpack, lasttarget, finditem o il nome AddObject. 0 significa nessun oggetto.

## Restituisce

String: testo del campo Title di Mobile. Stringa vuota se il titolo è sconosciuto, l'oggetto non è un carattere o manca ID. Non è serial, né un nome completo, né una serie di proprietà. GetAltName utilizza lo stesso campo di GetTitle.

## Comportamento

- La chiamata stessa legge i dati locali, non attende il server e non invia un solo clic. Per richiedere un nome/titolo, utilizzare ClickOnObject separatamente; la risposta arriva in modo asincrono.
- Per un carattere esistente è accettabile anche una stringa vuota. Il controllo Exists risponde ad un'altra domanda: se l'oggetto è caricato.
- Directory principale:  In questa implementazione, il nome alternativo viene mappato nel campo Title del personaggio.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.

Moduli registrati:
```text
UO.GetTitle(ObjID:Any) -> Any
```

La chiamata stessa legge i dati locali, non attende il server e non invia un solo clic. Per richiedere un nome/titolo, utilizzare ClickOnObject separatamente; la risposta arriva in modo asincrono.

Frammento testato C#:
```csharp
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetTitle

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per un carattere esistente è accettabile anche una stringa vuota. Il controllo Exists risponde ad un'altra domanda: se l'oggetto è caricato.

Frammento testato C#:
```csharp
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetTitle`.

String: testo del campo Title di Mobile. Stringa vuota se il titolo è sconosciuto, l'oggetto non è un carattere o manca ID. Non è serial, né un nome completo, né una serie di proprietà. GetAltName utilizza lo stesso campo di GetTitle.


## Esempi

### Il titolo del tuo personaggio

```vb
# Il titolo del tuo personaggio
#
# Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.
#
# String: testo del campo Title di Mobile. Stringa vuota se il titolo è sconosciuto, l'oggetto no
# manca il carattere o ID. Non è serial, né è un nome completo, né un array di proprietà. GetAltName
# utilizza lo stesso campo di GetTitle.

SUB Main()
    # ObjID=self è il carattere del cliente corrente.
    # title contiene solo il titolo; un campo vuoto non significa un errore di script.

    VAR title = UO.GetTitle('self')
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
# String: testo del campo Title di Mobile. Stringa vuota se il titolo è sconosciuto, l'oggetto no
# manca il carattere o ID. Non è serial, né è un nome completo, né un array di proprietà. GetAltName
# utilizza lo stesso campo di GetTitle.

SUB Main()
    # ObjID=id — serial dell'ultimo bersaglio. GetName e il titolo vengono letti separatamente.
    # La destinazione dell'elemento non ha un campo Title e fornirà una stringa vuota.

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetTitle(id)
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
# String: testo del campo Title di Mobile. Stringa vuota se il titolo è sconosciuto, l'oggetto no
# manca il carattere o ID. Non è serial, né è un nome completo, né un array di proprietà. GetAltName
# utilizza lo stesso campo di GetTitle.

SUB Main()
    # 350 — esempio di pausa in millisecondi dopo un singolo clic; questo non è il parametro getter.
    # Il server potrebbe rispondere più tardi o non trasferire il titolo. Conserva la gestione della stringa vuota.

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetTitle(id))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 350 — esempio di pausa in millisecondi dopo un singolo clic; questo non è il parametro getter.
- Il server potrebbe rispondere più tardi o non trasferire il titolo. Conserva la gestione della stringa vuota.

---

[ru](API-UO-GetTitle) · [en](API-UO-GetTitle-en) · [uk](API-UO-GetTitle-uk) · [de](API-UO-GetTitle-de) · [fr](API-UO-GetTitle-fr) · [it](API-UO-GetTitle-it) · [es](API-UO-GetTitle-es) · [zh-tw](API-UO-GetTitle-zh-tw) · [ja](API-UO-GetTitle-ja) · [ko](API-UO-GetTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

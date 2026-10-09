# UO.GetFindedList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Crea una copia della lista ID dell'ultima ricerca regolare.

## Sintassi esatta

```text
UO.GetFindedList(UserList:Any) -> Any
```

## Parametri

- `UserList` — Argomento di compatibilità obbligatorio. Nell'implementazione corrente non viene popolato né modificato: l'elenco viene restituito come risultato del comando. Puoi trasferire 0. Per una forma senza argomenti, utilizzare GetFoundItems.

## Restituisce

Array<Integer> è un array separato serial/ID nell'ordine dell'ultima ricerca. Array vuoto se non ci sono corrispondenze. Non contiene graphic, hue o Amount. La modifica dell'array restituito non modifica l'elenco di ricerca salvato.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- I dati appartengono all'ultima ricerca normale di questo script. FindType con argomenti 1–5, FindTypeEx, Count/CountEx/CountGround sostituiscono i risultati. Non sono necessari comandi avanzati di caratteri filtrati per modificare questa istantanea.
- Una nuova ricerca senza corrispondenze reimposta FindItem, FindCount e FindFullQuantity e cancella GetFoundItems. La sola lettura di un risultato non attiva una nuova ricerca.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Crea una copia della lista ID dell'ultima ricerca regolare. In questa fase vengono chiamati `GetFoundItems`. Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server. Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire. I dati appartengono all'ultima ricerca normale di questo script. FindType con argomenti 1–5, FindTypeEx, Count/CountEx/CountGround sostituiscono i risultati. Non sono necessari comandi avanzati di caratteri filtrati per modificare questa istantanea. Una nuova ricerca senza risultati reimposta FindItem, FindCount e FindFullQuantity e cancella GetFoundItems. La sola lettura di un risultato non attiva una nuova ricerca.

```csharp
case "getfindedlist":
                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetFoundItems

Il metodo `GetFoundItems` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[] GetFoundItems() => _foundItems.ToArray();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetFoundItems`.

Risultato del comando esterno: Array<Integer> - un array separato serial/ID nell'ordine dell'ultima ricerca. Array vuoto se non ci sono corrispondenze. Non contiene graphic, hue o Amount. La modifica dell'array restituito non modifica l'elenco di ricerca salvato.


## Esempi

### Ottieni la dimensione dell'elenco

```vb
# Ottieni la dimensione dell'elenco
#
# Crea una copia della lista ID dell'ultima ricerca regolare.
#
# Array<Integer> è un array separato serial/ID nell'ordine dell'ultima ricerca. Array vuoto se
# non ci sono corrispondenze. Non contiene graphic, hue o Amount. La modifica dell'array
# restituito non modifica l'elenco di ricerca salvato.

SUB Main()
    # Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di
    # uscita.
    # Lunghezza: numero di record/ID. Questa non è la somma di Amount in stack. L'elenco vuoto
    # restituisce 0.

    # Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di uscita.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di uscita.
- Lunghezza: numero di record/ID. Questa non è la somma di Amount in stack. L'elenco vuoto restituisce 0.

### Ignora tutti i ID trovati

```vb
# Ignora tutti i ID trovati
#
# Crea una copia della lista ID dell'ultima ricerca regolare.
#
# Array<Integer> è un array separato serial/ID nell'ordine dell'ultima ricerca. Array vuoto se
# non ci sono corrispondenze. Non contiene graphic, hue o Amount. La modifica dell'array
# restituito non modifica l'elenco di ricerca salvato.

SUB Main()
    # Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di
    # uscita.
    # items[i] - numerico serial. Hex viene utilizzato solo per l'uscita. Il ciclo non accede
    # all'ultimo indice.

    # Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di uscita.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di uscita.
- items[i] - numerico serial. Hex viene utilizzato solo per l'uscita. Il ciclo non accede all'ultimo indice.

### Controlla la prima voce prima di leggere

```vb
# Controlla la prima voce prima di leggere
#
# Crea una copia della lista ID dell'ultima ricerca regolare.
#
# Array<Integer> è un array separato serial/ID nell'ordine dell'ultima ricerca. Array vuoto se
# non ci sono corrispondenze. Non contiene graphic, hue o Amount. La modifica dell'array
# restituito non modifica l'elenco di ricerca salvato.

SUB Main()
    # Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di
    # uscita.
    # Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto
    # adesso. L'ordine senza una cernita esplicita non significa vicinanza.

    # Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di uscita.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di uscita.
- Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto adesso. L'ordine senza una cernita esplicita non significa vicinanza.

---

[ru](API-UO-GetFindedList) · [en](API-UO-GetFindedList-en) · [uk](API-UO-GetFindedList-uk) · [de](API-UO-GetFindedList-de) · [fr](API-UO-GetFindedList-fr) · [it](API-UO-GetFindedList-it) · [es](API-UO-GetFindedList-es) · [zh-tw](API-UO-GetFindedList-zh-tw) · [ja](API-UO-GetFindedList-ja) · [ko](API-UO-GetFindedList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

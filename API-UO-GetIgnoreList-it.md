# UO.GetIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Mostra ID specifico aggiunto al filtro serial tramite Ignore. Aiuta a verificare quali elementi sono già stati elaborati e sono esclusi dalla ricerca. Le regole con nome type/hue di AddIgnoreList non sono incluse in questo array.

## Sintassi esatta

```text
UO.GetIgnoreList() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Array<Integer> — serial dall'elenco Ignore in ordine numerico crescente ID. Array vuoto quando l'elenco è vuoto. ID potrebbe non esistere più al mondo; Queste sono regole di ricerca, non un elenco di elementi visibili.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Nel client, l'insieme appartiene allo stato generale degli script del profilo. L'array è una copia di: IgnoreOff(serial) cancella un'eccezione, IgnoreReset cancella tutti i serial. Non disabilitano le regole type/hue selezionate; richiedono SelectIgnoreList, DeleteIgnoreList o ClearIgnoreList. GetContent/GetEquipment e GetWorldItems senza argomenti non applicano questo filtro da soli.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Mostra ID specifico aggiunto al filtro serial tramite Ignore. Aiuta a verificare quali elementi sono già stati elaborati e sono esclusi dalla ricerca. Le regole con nome type/hue di AddIgnoreList non sono incluse in questo array. In questa fase vengono chiamati `GetIgnoreList`. Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server. Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire. Nel client, l'insieme appartiene allo stato generale degli script del profilo. L'array è una copia: IgnoreOff(serial) cancella un'eccezione, IgnoreReset cancella tutti i serial. Non disabilitano le regole type/hue selezionate; richiedono SelectIgnoreList, DeleteIgnoreList o ClearIgnoreList. GetContent/GetEquipment e GetWorldItems senza argomenti non applicano questo filtro da soli.

```csharp
case "getignorelist":
                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetIgnoreList

Il metodo `GetIgnoreList` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `IgnoredSerials` viene letto o modificato.

```csharp
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetIgnoreList`.

Risultato del comando esterno: Array<Integer> - serial dall'elenco Ignore in ordine numerico crescente ID. Array vuoto quando l'elenco è vuoto. ID potrebbe non esistere più al mondo; Queste sono regole di ricerca, non un elenco di elementi visibili.


## Esempi

### Ottieni la dimensione dell'elenco

```vb
# Ottieni la dimensione dell'elenco
#
# Mostra ID specifico aggiunto al filtro serial tramite Ignore. Aiuta a verificare quali
# elementi sono già stati elaborati e sono esclusi dalla ricerca. Le regole con nome type/hue di
# AddIgnoreList non sono incluse in questo array.
#
# Array<Integer> — serial dall'elenco Ignore in ordine numerico crescente ID. Array vuoto quando
# l'elenco è vuoto. ID potrebbe non esistere più al mondo; Queste sono regole di ricerca, non un
# elenco di elementi visibili.

SUB Main()
    # Non ci sono parametri; viene letta un'istantanea delle eccezioni serial evidenti. Un array
    # vuoto non significa che non esistono regole con nome type/hue.
    # Lunghezza: numero di record/ID. Questa non è la somma di Amount in stack. L'elenco vuoto
    # restituisce 0.

    # Non ci sono parametri; viene letta un'istantanea delle eccezioni serial evidenti. Un array vuoto non significa che non esistono regole con nome type/hue.
    VAR items = UO.GetIgnoreList()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri; viene letta un'istantanea delle eccezioni serial evidenti. Un array vuoto non significa che non esistono regole con nome type/hue.
- Lunghezza: numero di record/ID. Questa non è la somma di Amount in stack. L'elenco vuoto restituisce 0.

### Ignora tutti i ID trovati

```vb
# Ignora tutti i ID trovati
#
# Mostra ID specifico aggiunto al filtro serial tramite Ignore. Aiuta a verificare quali
# elementi sono già stati elaborati e sono esclusi dalla ricerca. Le regole con nome type/hue di
# AddIgnoreList non sono incluse in questo array.
#
# Array<Integer> — serial dall'elenco Ignore in ordine numerico crescente ID. Array vuoto quando
# l'elenco è vuoto. ID potrebbe non esistere più al mondo; Queste sono regole di ricerca, non un
# elenco di elementi visibili.

SUB Main()
    # Non ci sono parametri; viene letta un'istantanea delle eccezioni serial evidenti. Un array
    # vuoto non significa che non esistono regole con nome type/hue.
    # items[i] - numerico serial. Hex viene utilizzato solo per l'uscita. Il ciclo non accede
    # all'ultimo indice.

    # Non ci sono parametri; viene letta un'istantanea delle eccezioni serial evidenti. Un array vuoto non significa che non esistono regole con nome type/hue.
    VAR items = UO.GetIgnoreList()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri; viene letta un'istantanea delle eccezioni serial evidenti. Un array vuoto non significa che non esistono regole con nome type/hue.
- items[i] - numerico serial. Hex viene utilizzato solo per l'uscita. Il ciclo non accede all'ultimo indice.

### Controlla la prima voce prima di leggere

```vb
# Controlla la prima voce prima di leggere
#
# Mostra ID specifico aggiunto al filtro serial tramite Ignore. Aiuta a verificare quali
# elementi sono già stati elaborati e sono esclusi dalla ricerca. Le regole con nome type/hue di
# AddIgnoreList non sono incluse in questo array.
#
# Array<Integer> — serial dall'elenco Ignore in ordine numerico crescente ID. Array vuoto quando
# l'elenco è vuoto. ID potrebbe non esistere più al mondo; Queste sono regole di ricerca, non un
# elenco di elementi visibili.

SUB Main()
    # Non ci sono parametri; viene letta un'istantanea delle eccezioni serial evidenti. Un array
    # vuoto non significa che non esistono regole con nome type/hue.
    # Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto
    # adesso. L'ordine senza una cernita esplicita non significa vicinanza.

    # Non ci sono parametri; viene letta un'istantanea delle eccezioni serial evidenti. Un array vuoto non significa che non esistono regole con nome type/hue.
    VAR items = UO.GetIgnoreList()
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

- Non ci sono parametri; viene letta un'istantanea delle eccezioni serial evidenti. Un array vuoto non significa che non esistono regole con nome type/hue.
- Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto adesso. L'ordine senza una cernita esplicita non significa vicinanza.

---

[ru](API-UO-GetIgnoreList) · [en](API-UO-GetIgnoreList-en) · [uk](API-UO-GetIgnoreList-uk) · [de](API-UO-GetIgnoreList-de) · [fr](API-UO-GetIgnoreList-fr) · [it](API-UO-GetIgnoreList-it) · [es](API-UO-GetIgnoreList-es) · [zh-tw](API-UO-GetIgnoreList-zh-tw) · [ja](API-UO-GetIgnoreList-ja) · [ko](API-UO-GetIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

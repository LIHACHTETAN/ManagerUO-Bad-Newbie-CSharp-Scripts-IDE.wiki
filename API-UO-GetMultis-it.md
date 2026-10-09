# UO.GetMultis

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Elenco degli oggetti caricati riconosciuti dal client come case/multi.

## Sintassi esatta

```text
UO.GetMultis() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Array<Integer> - Elementi mondiali serial per i quali IsHouse restituisce 1. Array vuoto se non sono presenti tali oggetti. Queste sono le case ID, non un elenco di componenti grafici, non coordinate e non un elenco di tutte le case sul server.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- I dati vengono letti dagli elementi del mondo caricati. Per i componenti di una casa, utilizzare GetMultiAllParts(serial).

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Elenco degli oggetti caricati riconosciuti dal client come home/multi. In questa fase vengono chiamati `GetWorldItems`, `IsHouse`. Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server. Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire. I dati vengono letti dagli elementi del mondo caricati. Per i componenti di una casa, utilizzare GetMultiAllParts(serial).

```csharp
case "getmultis":
                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetWorldItems

Il metodo `GetWorldItems` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetWorldItems`.

#### 3. IsHouse

Il metodo `IsHouse` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsHouse`.

Risultato del comando esterno: Array<Integer> - Oggetti del mondo serial, per i quali IsHouse restituisce 1. Array vuoto se non sono presenti tali oggetti. Queste sono le case ID, non un elenco di componenti grafici, non coordinate e non un elenco di tutte le case sul server.


## Esempi

### Ottieni la dimensione dell'elenco

```vb
# Ottieni la dimensione dell'elenco
#
# Elenco degli oggetti caricati riconosciuti dal client come case/multi.
#
# Array<Integer> - Elementi mondiali serial per i quali IsHouse restituisce 1. Array vuoto se
# non sono presenti tali oggetti. Queste sono le case ID, non un elenco di componenti grafici,
# non coordinate e non un elenco di tutte le case sul server.

SUB Main()
    # Non ci sono parametri; vengono selezionati gli elementi caricati di case/multi.
    # Lunghezza: numero di record/ID. Questa non è la somma di Amount in stack. L'elenco vuoto
    # restituisce 0.

    # Non ci sono parametri; vengono selezionati gli elementi caricati di case/multi.
    VAR items = UO.GetMultis()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri; vengono selezionati gli elementi caricati di case/multi.
- Lunghezza: numero di record/ID. Questa non è la somma di Amount in stack. L'elenco vuoto restituisce 0.

### Ignora tutti i ID trovati

```vb
# Ignora tutti i ID trovati
#
# Elenco degli oggetti caricati riconosciuti dal client come case/multi.
#
# Array<Integer> - Elementi mondiali serial per i quali IsHouse restituisce 1. Array vuoto se
# non sono presenti tali oggetti. Queste sono le case ID, non un elenco di componenti grafici,
# non coordinate e non un elenco di tutte le case sul server.

SUB Main()
    # Non ci sono parametri; vengono selezionati gli elementi caricati di case/multi.
    # items[i] - numerico serial. Hex viene utilizzato solo per l'uscita. Il ciclo non accede
    # all'ultimo indice.

    # Non ci sono parametri; vengono selezionati gli elementi caricati di case/multi.
    VAR items = UO.GetMultis()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri; vengono selezionati gli elementi caricati di case/multi.
- items[i] - numerico serial. Hex viene utilizzato solo per l'uscita. Il ciclo non accede all'ultimo indice.

### Controlla la prima voce prima di leggere

```vb
# Controlla la prima voce prima di leggere
#
# Elenco degli oggetti caricati riconosciuti dal client come case/multi.
#
# Array<Integer> - Elementi mondiali serial per i quali IsHouse restituisce 1. Array vuoto se
# non sono presenti tali oggetti. Queste sono le case ID, non un elenco di componenti grafici,
# non coordinate e non un elenco di tutte le case sul server.

SUB Main()
    # Non ci sono parametri; vengono selezionati gli elementi caricati di case/multi.
    # Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto
    # adesso. L'ordine senza una cernita esplicita non significa vicinanza.

    # Non ci sono parametri; vengono selezionati gli elementi caricati di case/multi.
    VAR items = UO.GetMultis()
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

- Non ci sono parametri; vengono selezionati gli elementi caricati di case/multi.
- Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto adesso. L'ordine senza una cernita esplicita non significa vicinanza.

---

[ru](API-UO-GetMultis) · [en](API-UO-GetMultis-en) · [uk](API-UO-GetMultis-uk) · [de](API-UO-GetMultis-de) · [fr](API-UO-GetMultis-fr) · [it](API-UO-GetMultis-it) · [es](API-UO-GetMultis-es) · [zh-tw](API-UO-GetMultis-zh-tw) · [ja](API-UO-GetMultis-ja) · [ko](API-UO-GetMultis-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

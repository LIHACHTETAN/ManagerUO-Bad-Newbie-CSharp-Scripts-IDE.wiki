# UO.GetEquipment

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l'elenco delle apparecchiature su livelli di oggetti diversi da zero.

## Sintassi esatta

```text
UO.GetEquipment(ID:Any) -> Any
```

## Parametri

- `ID` — Serial/ID di un oggetto specifico: Integer, stringa decimale/hex o alias stabilito self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type. Le linee my/backpack selezionano lo zaino. Solo i terreni selezionati espliciti 0, "0" o "ground". Un alias sconosciuto, uno zaino mancante, un ID negativo o un tipo di valore inappropriato generano un array vuoto.

## Restituisce

Array<Integer> - serial di ogni articolo il cui Container è uguale a ID e Layer non è uguale a Invalid. Per ground/0, viene restituito uno Array vuoto. Senza voci viene restituito uno Array vuoto. L'elenco contiene ID, non type e nessun livello.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Non è previsto l'attraversamento ricorsivo dei sacchetti nidificati, l'ordinamento per distanza o il filtro Ignore o FindDistance/FindVertical. L'istantanea del normale FindType non cambia.
- GetEquipment(self) include lo zaino e altri strati noti diversi da zero; Il semplice fatto di uno strato non significa che si indossa un'arma o un'armatura. GetContent(self) può includere equipaggiamento perché il suo genitore è un personaggio.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge l'elenco delle apparecchiature su livelli di oggetti diversi da zero. In questa fase vengono chiamati `GetEquipment`, `GetContent`. Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server. Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire. Non è previsto l'attraversamento ricorsivo dei sacchetti nidificati, l'ordinamento per distanza o il filtro Ignore o FindDistance/FindVertical. La foto del normale FindType non cambia. GetEquipment(self) include lo zaino e altri strati noti diversi da zero; Il semplice fatto di uno strato non significa che si indossa un'arma o un'armatura. GetContent(self) può includere equipaggiamento perché il suo genitore è un personaggio.

```csharp
case "getequipment":
                {
                    InjectionValue selection = arguments[0];
                    bool ground = false, explicitZero;
                    int container;
                    if (selection.Kind == InjectionValueKind.String)
                    {
                        string text = Text(0).Trim();
                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);
                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;
                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)
                            ? bridge.Backpack : GetObject(text);
                    }
                    else
                    {
                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)
                            return new InjectionValue(Array.Empty<InjectionValue>());
                        container = Arg(0);
                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;
                    }
                    // Only an explicit ground/zero selector may query world items.
                    if (container < 0 || container == 0 && !ground && !explicitZero)
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);
                    int[] items = equipment
                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)
                        : bridge.GetContent(container);
                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());
                }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetObject

Il metodo `GetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetObject`.

#### 3. GetObject

Il metodo `GetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetObject`.

#### 4. GetObject

Il metodo `GetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetObject`.

#### 5. GetObject

Il metodo `GetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; funzione `GetObject`.

#### 6. GetEquipment

Il metodo `GetEquipment` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)
            .Select(item => (int)item.Serial).ToArray());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetEquipment`.

#### 7. GetContent

Il metodo `GetContent` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))
            .Select(item => (int)item.Serial).ToArray());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetContent`.

Il risultato del comando esterno: Array<Integer> - serial di ogni articolo il cui Container è uguale a ID e Layer non è uguale a Invalid. Per ground/0, viene restituito uno Array vuoto. Senza voci viene restituito uno Array vuoto. L'elenco contiene ID, non type e nessun livello.


## Esempi

### Ottieni la dimensione dell'elenco

```vb
# Ottieni la dimensione dell'elenco
#
# Legge l'elenco delle apparecchiature su livelli di oggetti diversi da zero.
#
# Array<Integer> - serial di ogni articolo il cui Container è uguale a ID e Layer non è uguale a
# Invalid. Per ground/0, viene restituito uno Array vuoto. Senza voci viene restituito uno Array
# vuoto. L'elenco contiene ID, non type e nessun livello.

SUB Main()
    # ID="self" - personaggio attuale, vengono selezionati i suoi elementi diretti con Layer diverso
    # da zero.
    # Lunghezza: numero di record/ID. Questa non è la somma di Amount in stack. L'elenco vuoto
    # restituisce 0.

    # ID="self" - personaggio attuale, vengono selezionati i suoi elementi diretti con Layer diverso da zero.
    VAR items = UO.GetEquipment('self')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ID="self" - personaggio attuale, vengono selezionati i suoi elementi diretti con Layer diverso da zero.
- Lunghezza: numero di record/ID. Questa non è la somma di Amount in stack. L'elenco vuoto restituisce 0.

### Ignora tutti i ID trovati

```vb
# Ignora tutti i ID trovati
#
# Legge l'elenco delle apparecchiature su livelli di oggetti diversi da zero.
#
# Array<Integer> - serial di ogni articolo il cui Container è uguale a ID e Layer non è uguale a
# Invalid. Per ground/0, viene restituito uno Array vuoto. Senza voci viene restituito uno Array
# vuoto. L'elenco contiene ID, non type e nessun livello.

SUB Main()
    # ID="self" - personaggio attuale, vengono selezionati i suoi elementi diretti con Layer diverso
    # da zero.
    # items[i] - numerico serial. Hex viene utilizzato solo per l'uscita. Il ciclo non accede
    # all'ultimo indice.

    # ID="self" - personaggio attuale, vengono selezionati i suoi elementi diretti con Layer diverso da zero.
    VAR items = UO.GetEquipment('self')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ID="self" - personaggio attuale, vengono selezionati i suoi elementi diretti con Layer diverso da zero.
- items[i] - numerico serial. Hex viene utilizzato solo per l'uscita. Il ciclo non accede all'ultimo indice.

### Controlla la prima voce prima di leggere

```vb
# Controlla la prima voce prima di leggere
#
# Legge l'elenco delle apparecchiature su livelli di oggetti diversi da zero.
#
# Array<Integer> - serial di ogni articolo il cui Container è uguale a ID e Layer non è uguale a
# Invalid. Per ground/0, viene restituito uno Array vuoto. Senza voci viene restituito uno Array
# vuoto. L'elenco contiene ID, non type e nessun livello.

SUB Main()
    # ID="self" - personaggio attuale, vengono selezionati i suoi elementi diretti con Layer diverso
    # da zero.
    # Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto
    # adesso. L'ordine senza una cernita esplicita non significa vicinanza.

    # ID="self" - personaggio attuale, vengono selezionati i suoi elementi diretti con Layer diverso da zero.
    VAR items = UO.GetEquipment('self')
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

- ID="self" - personaggio attuale, vengono selezionati i suoi elementi diretti con Layer diverso da zero.
- Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto adesso. L'ordine senza una cernita esplicita non significa vicinanza.

---

[ru](API-UO-GetEquipment) · [en](API-UO-GetEquipment-en) · [uk](API-UO-GetEquipment-uk) · [de](API-UO-GetEquipment-de) · [fr](API-UO-GetEquipment-fr) · [it](API-UO-GetEquipment-it) · [es](API-UO-GetEquipment-es) · [zh-tw](API-UO-GetEquipment-zh-tw) · [ja](API-UO-GetEquipment-ja) · [ko](API-UO-GetEquipment-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

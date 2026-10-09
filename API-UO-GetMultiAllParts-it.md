# UO.GetMultiAllParts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge i record di un componente di una casa.

## Sintassi esatta

```text
UO.GetMultiAllParts(MultiID:Any) -> Any
```

## Parametri

- `MultiID` — Serial/ID di un oggetto specifico: Integer, stringa decimale/hex o alias stabilito self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type. Ci deve essere ID caricato a casa in HouseManager.

## Restituisce

Array<Array<Integer>>. Ogni riga contiene i campi 9: [0] graphic/type componenti, [1] hue, [2] mondo X, [3] mondo Y, [4] mondo Z, [5] multiOffsetX - offset di X da multi, [6] multiOffsetY - offset di Y, [7] multiOffsetZ - offset di Z, [8] multiSerial - serial a casa. Nessun componente: Array vuoto. Graphic non è ID; I singoli componenti statici non hanno qui il proprio serial.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Vengono restituiti i componenti noti e non cancellati HouseManager. Le schede statiche separate e land non sono incluse in questo elenco. Le righe sono un'istantanea; l'ordine fisso o l'ordinamento tramite Z non è promesso.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge i record di un componente di una casa. In questa fase vengono chiamati `GetMultiAllParts`. Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server. Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire. Vengono restituiti i componenti HouseManager noti e non eliminati. Le schede statiche separate e le land non sono incluse in questo elenco. Le righe sono un'istantanea; l'ordine fisso o l'ordinamento tramite Z non è promesso.

```csharp
case "getmultiallparts":
                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetMultiAllParts

Il metodo `GetMultiAllParts` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[][] GetMultiAllParts(int multiId) => Invoke(() =>
        {
            if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house))
                return Array.Empty<int[]>();

            return house.Components
                .Where(component => component != null && !component.IsDestroyed)
                .Select(component => new[]
                {
                    (int)component.Graphic,
                    (int)component.Hue,
                    (int)component.X,
                    (int)component.Y,
                    (int)component.Z,
                    component.MultiOffsetX,
                    component.MultiOffsetY,
                    component.MultiOffsetZ,
                    multiId
                })
                .ToArray();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetMultiAllParts`.

Risultato del comando esterno: Array<Array<Integer>>. Ogni riga contiene i campi 9: [0] graphic/type componenti, [1] hue, [2] mondo X, [3] mondo Y, [4] mondo Z, [5] multiOffsetX - offset di X da multi, [6] multiOffsetY - offset di Y, [7] multiOffsetZ - offset di Z, [8] multiSerial - serial a casa. Nessun componente: Array vuoto. Graphic non è ID; I singoli componenti statici non hanno qui il proprio serial.


## Esempi

### Contare i componenti

```vb
# Contare i componenti
#
# Legge i record di un componente di una casa.
#
# Array<Array<Integer>>. Ogni riga contiene i campi 9: [0] graphic/type componenti, [1] hue, [2]
# mondo X, [3] mondo Y, [4] mondo Z, [5] multiOffsetX - offset di X da multi, [6] multiOffsetY -
# offset di Y, [7] multiOffsetZ - offset di Z, [8] multiSerial - serial a casa. Nessun
# componente: Array vuoto. Graphic non è ID; I singoli componenti statici non hanno qui il
# proprio serial.

SUB Main()
    # Innanzitutto, viene selezionata una casa caricata.
    # La lunghezza è il numero di componenti, non la loro altezza o il numero di case.

    # Innanzitutto, viene selezionata una casa caricata.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Innanzitutto, viene selezionata una casa caricata.
- La lunghezza è il numero di componenti, non la loro altezza o il numero di case.

### Leggi graphic e la posizione del primo componente

```vb
# Leggi graphic e la posizione del primo componente
#
# Legge i record di un componente di una casa.
#
# Array<Array<Integer>>. Ogni riga contiene i campi 9: [0] graphic/type componenti, [1] hue, [2]
# mondo X, [3] mondo Y, [4] mondo Z, [5] multiOffsetX - offset di X da multi, [6] multiOffsetY -
# offset di Y, [7] multiOffsetZ - offset di Z, [8] multiSerial - serial a casa. Nessun
# componente: Array vuoto. Graphic non è ID; I singoli componenti statici non hanno qui il
# proprio serial.

SUB Main()
    # parts[0] è la prima riga dell'array. Lei [0] - type, [2]/[3]/[4] - mondo X/Y/Z.
    # Gli indici [5]/[6]/[7] contengono invece offset relativi.

    # parts[0] è la prima riga dell'array. Lei [0] - type, [2]/[3]/[4] - mondo X/Y/Z.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    IF GetArrayLength(parts) > 0 THEN
        VAR part = parts[0]
        UO.Print('Type: 0x' + Hex(part[0]))
        UO.Print(STR(part[2]) + ',' + STR(part[3]) + ',' + STR(part[4]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- parts[0] è la prima riga dell'array. Lei [0] - type, [2]/[3]/[4] - mondo X/Y/Z.
- Gli indici [5]/[6]/[7] contengono invece offset relativi.

### Bypassare i componenti e dedurre i proprietari

```vb
# Bypassare i componenti e dedurre i proprietari
#
# Legge i record di un componente di una casa.
#
# Array<Array<Integer>>. Ogni riga contiene i campi 9: [0] graphic/type componenti, [1] hue, [2]
# mondo X, [3] mondo Y, [4] mondo Z, [5] multiOffsetX - offset di X da multi, [6] multiOffsetY -
# offset di Y, [7] multiOffsetZ - offset di Z, [8] multiSerial - serial a casa. Nessun
# componente: Array vuoto. Graphic non è ID; I singoli componenti statici non hanno qui il
# proprio serial.

SUB Main()
    # [8] - serial a casa, [7] - compensare i componenti Z.
    # Non passare part[0] a un comando che prevede serial a casa: questo è graphic di un componente
    # separato.

    # [8] - serial a casa, [7] - compensare i componenti Z.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    VAR i = 0
    WHILE i < GetArrayLength(parts)
        VAR part = parts[i]
        UO.Print('Multi: 0x' + Hex(part[8]) + ', offset Z: ' + STR(part[7]))
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- [8] - serial a casa, [7] - compensare i componenti Z.
- Non passare part[0] a un comando che prevede serial a casa: questo è graphic di un componente separato.

---

[ru](API-UO-GetMultiAllParts) · [en](API-UO-GetMultiAllParts-en) · [uk](API-UO-GetMultiAllParts-uk) · [de](API-UO-GetMultiAllParts-de) · [fr](API-UO-GetMultiAllParts-fr) · [it](API-UO-GetMultiAllParts-it) · [es](API-UO-GetMultiAllParts-es) · [zh-tw](API-UO-GetMultiAllParts-zh-tw) · [ja](API-UO-GetMultiAllParts-ja) · [ko](API-UO-GetMultiAllParts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

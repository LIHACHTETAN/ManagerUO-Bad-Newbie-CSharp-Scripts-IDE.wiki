# UO.GetMultiPartsAtPosition

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge i componenti delle case nella cella del mondo specificata.

## Sintassi esatta

```text
UO.GetMultiPartsAtPosition(X:Any, Y:Any) -> Any
```

## Parametri

- `X` — Coordinata mondiale X della cella della mappa corrente, non l'offset all'interno della casa.
- `Y` — Coordinata mondiale Y della cella. Vengono restituiti i componenti di tutte le case caricate in questa cella, a tutte le altezze Z.

## Restituisce

Array<Array<Integer>>. Ogni riga contiene i campi 9: [0] graphic/type componenti, [1] hue, [2] mondo X, [3] mondo Y, [4] mondo Z, [5] multiOffsetX - offset di X da multi, [6] multiOffsetY - offset di Y, [7] multiOffsetZ - offset di Z, [8] multiSerial - serial a casa. Nessun componente: Array vuoto. Graphic non è ID; I singoli componenti statici non hanno qui il proprio serial.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Vengono restituiti i componenti noti e non cancellati HouseManager. Le schede statiche separate e land non sono incluse in questo elenco. Le righe sono un'istantanea; l'ordine fisso o l'ordinamento tramite Z non è promesso.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge i componenti delle case nella cella del mondo specificata. In questa fase vengono chiamati `GetMultiPartsAtPosition`. Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server. Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire. Vengono restituiti i componenti HouseManager noti e non eliminati. Le schede statiche separate e le land non sono incluse in questo elenco. Le righe sono un'istantanea; l'ordine fisso o l'ordinamento tramite Z non è promesso.

```csharp
case "getmultipartsatposition":
                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetMultiPartsAtPosition

Il metodo `GetMultiPartsAtPosition` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[][] GetMultiPartsAtPosition(int x, int y) => Invoke(() =>
            _world.HouseManager.Houses
                .SelectMany(house => house.GetMultiAt(x, y)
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
                        unchecked((int)house.Serial)
                    }))
                .ToArray());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetMultiPartsAtPosition`.

Risultato del comando esterno: Array<Array<Integer>>. Ogni riga contiene i campi 9: [0] graphic/type componenti, [1] hue, [2] mondo X, [3] mondo Y, [4] mondo Z, [5] multiOffsetX - offset di X da multi, [6] multiOffsetY - offset di Y, [7] multiOffsetZ - offset di Z, [8] multiSerial - serial a casa. Nessun componente: Array vuoto. Graphic non è ID; I singoli componenti statici non hanno qui il proprio serial.


## Esempi

### Contare i componenti

```vb
# Contare i componenti
#
# Legge i componenti delle case nella cella del mondo specificata.
#
# Array<Array<Integer>>. Ogni riga contiene i campi 9: [0] graphic/type componenti, [1] hue, [2]
# mondo X, [3] mondo Y, [4] mondo Z, [5] multiOffsetX - offset di X da multi, [6] multiOffsetY -
# offset di Y, [7] multiOffsetZ - offset di Z, [8] multiSerial - serial a casa. Nessun
# componente: Array vuoto. Graphic non è ID; I singoli componenti statici non hanno qui il
# proprio serial.

SUB Main()
    # X/Y - la posizione attuale del personaggio.
    # La lunghezza è il numero di componenti, non la loro altezza o il numero di case.

    # X/Y - la posizione attuale del personaggio.
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- X/Y - la posizione attuale del personaggio.
- La lunghezza è il numero di componenti, non la loro altezza o il numero di case.

### Leggi graphic e la posizione del primo componente

```vb
# Leggi graphic e la posizione del primo componente
#
# Legge i componenti delle case nella cella del mondo specificata.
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
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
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
# Legge i componenti delle case nella cella del mondo specificata.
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
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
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

[ru](API-UO-GetMultiPartsAtPosition) · [en](API-UO-GetMultiPartsAtPosition-en) · [uk](API-UO-GetMultiPartsAtPosition-uk) · [de](API-UO-GetMultiPartsAtPosition-de) · [fr](API-UO-GetMultiPartsAtPosition-fr) · [it](API-UO-GetMultiPartsAtPosition-it) · [es](API-UO-GetMultiPartsAtPosition-es) · [zh-tw](API-UO-GetMultiPartsAtPosition-zh-tw) · [ja](API-UO-GetMultiPartsAtPosition-ja) · [ko](API-UO-GetMultiPartsAtPosition-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

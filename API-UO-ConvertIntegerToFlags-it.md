# UO.ConvertIntegerToFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Analizza la maschera numerica tile flags in un array di nomi di enumerazione TileFlag.

## Sintassi esatta

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```

## Parametri

- `Group` — Integer: solo 1 o 2 abilitano la conversione; qualsiasi altro valore risulta in un array vuoto.
- `Value` — Una maschera che Arg converte in 32-bit Integer con segno, quindi bridge porta a ulong. Per flag 64-bit elevati, questo formato non preserva la maschera completa.

## Restituisce

Array stringhe con nomi diversi da TileFlag, i cui bit sono completamente presenti nella maschera. La maschera 0 fornisce un array vuoto.

## Comportamento

- Group 1 e 2 utilizzano lo stesso Enum.GetValues<TileFlag>, non directory diverse. Questa è una trasformazione della maschera locale; I dati tiledata non sono richiesti.
- La registrazione API utilizza Any, ma il dispatcher Arg(1) trasmette int. int sign-extends negativo se ridotto a ulong. GetTileFlags restituisce anche solo i bit bassi di 32 come signed Integer: questa coppia compatibile non fornisce il contratto di bit 64 completo di tiledata.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Analizza la maschera numerica tile flags in un array di nomi di enumerazione TileFlag. In questa fase vengono chiamati `ConvertTileFlags`. Group 1 e 2 utilizzano lo stesso Enum.GetValues<TileFlag>, non directory diverse. Questa è una trasformazione della maschera locale; I dati tiledata non sono richiesti. La registrazione API utilizza Any, ma il dispatcher Arg(1) trasmette int. int sign-extends negativo se ridotto a ulong. GetTileFlags restituisce anche solo i bit bassi di 32 come signed Integer: questa coppia compatibile non fornisce il contratto di bit 64 completo di tiledata.

```csharp
case "convertintegertoflags":
                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))
                        .Select(flag => new InjectionValue(flag)).ToArray());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ConvertTileFlags

Il metodo `ConvertTileFlags` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>
        {
            if (group != 1 && group != 2) return Array.Empty<string>();
            ulong flags = unchecked((ulong)value);
            return Enum.GetValues<TileFlag>()
                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)
                .Select(flag => flag.ToString())
                .ToArray();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ConvertTileFlags`.

Risultato del comando esterno: righe Array con nomi diversi da zero TileFlag, i cui bit sono completamente presenti nella maschera. La maschera 0 fornisce un array vuoto.


## Esempi

### Maschera nulla

```vb
# Maschera nulla
#
# Analizza la maschera numerica tile flags in un array di nomi di enumerazione TileFlag.
#
# Array stringhe con nomi diversi da TileFlag, i cui bit sono completamente presenti nella
# maschera. La maschera 0 fornisce un array vuoto.

SUB Main()
    # Nella maschera 0 non è presente alcun flag diverso da zero.

    # Nella maschera 0 non è presente alcun flag diverso da zero.
    VAR flags = UO.ConvertIntegerToFlags(1,0)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nella maschera 0 non è presente alcun flag diverso da zero.

### Maschera a bit basso

```vb
# Maschera a bit basso
#
# Analizza la maschera numerica tile flags in un array di nomi di enumerazione TileFlag.
#
# Array stringhe con nomi diversi da TileFlag, i cui bit sono completamente presenti nella
# maschera. La maschera 0 fornisce un array vuoto.

SUB Main()
    # L'array contiene i nomi reali TileFlag della maschera selezionata.

    # L'array contiene i nomi reali TileFlag della maschera selezionata.
    VAR flags = UO.ConvertIntegerToFlags(2,1)
    FOR i = 0 TO GetArrayLength(flags)-1
        UO.Print(flags[i])
    NEXT
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'array contiene i nomi reali TileFlag della maschera selezionata.

### Gruppo sbagliato

```vb
# Gruppo sbagliato
#
# Analizza la maschera numerica tile flags in un array di nomi di enumerazione TileFlag.
#
# Array stringhe con nomi diversi da TileFlag, i cui bit sono completamente presenti nella
# maschera. La maschera 0 fornisce un array vuoto.

SUB Main()
    # Il gruppo 0 non viene accettato da questo comando e restituisce un array vuoto.

    # Il gruppo 0 non viene accettato da questo comando e restituisce un array vuoto.
    VAR flags = UO.ConvertIntegerToFlags(0,1)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il gruppo 0 non viene accettato da questo comando e restituisce un array vuoto.

---

[ru](API-UO-ConvertIntegerToFlags) · [en](API-UO-ConvertIntegerToFlags-en) · [uk](API-UO-ConvertIntegerToFlags-uk) · [de](API-UO-ConvertIntegerToFlags-de) · [fr](API-UO-ConvertIntegerToFlags-fr) · [it](API-UO-ConvertIntegerToFlags-it) · [es](API-UO-ConvertIntegerToFlags-es) · [zh-tw](API-UO-ConvertIntegerToFlags-zh-tw) · [ja](API-UO-ConvertIntegerToFlags-ja) · [ko](API-UO-ConvertIntegerToFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# val

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Analizza l'intera stringa come numero intero o frazione.

## Sintassi esatta

```text
val(str:String) -> Any
```

## Parametri

- `str` — Testo numerico con segno facoltativo, spazi esterni, punto decimale ed esponente. Hex 0x non è supportato: utilizzare ASC(text,fallback) o UO.Hex2Int.

## Restituisce

Integer, se sei riuscito a smontare Int32; altrimenti Decimal, se era possibile smontare double; altrimenti Integer 0. L'input non valido non è distinguibile da un risultato del numero 0. All'interno dello Decimal viene utilizzato lo double, non il tipo finanziario decimal.

## Comportamento

- Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso.
- Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Val

Analizza l'intera stringa come numero intero o frazione.

Moduli registrati:
```text
val(str:String) -> Any
```

Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso.

Frammento testato C#:
```csharp
public static InjectionValue Val(string str)
        {
            if (int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out var integer))
                return new InjectionValue(integer);
            else if (double.TryParse(str, NumberStyles.Float, CultureInfo.InvariantCulture, out var dec))
                return new InjectionValue(dec);

            return InjectionValue.Zero;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; funzione `Val`.

Integer, se sei riuscito a smontare Int32; altrimenti Decimal, se era possibile smontare double; altrimenti Integer 0. L'input non valido non è distinguibile da un risultato del numero 0. All'interno dello Decimal viene utilizzato lo double, non il tipo finanziario decimal.


## Esempi

### Quantità intera

```vb
# Quantità intera
#
# Analizza l'intera stringa come numero intero o frazione.
#
# Integer, se sei riuscito a smontare Int32; altrimenti Decimal, se era possibile smontare double; altrimenti
# Integer 0. L'input non valido non è distinguibile da un risultato del numero 0. All'interno di Decimal
# Viene utilizzato double, non il tipo finanziario decimal.

SUB Main()
    # L'intera linea rientra in Int32.
    # Risultato previsto: 350 (Integer). result memorizza il risultato dell'espressione; Solo Print
    # lo mostra.

    VAR result = val('350')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'intera linea rientra in Int32.
- Risultato previsto: 350 (Integer). result memorizza il risultato dell'espressione; Print lo mostra solo.

### Frazione con esponente

```vb
# Frazione con esponente
#
# Analizza l'intera stringa come numero intero o frazione.
#
# Integer, se sei riuscito a smontare Int32; altrimenti Decimal, se era possibile smontare double; altrimenti
# Integer 0. L'input non valido non è distinguibile da un risultato del numero 0. All'interno di Decimal
# Viene utilizzato double, non il tipo finanziario decimal.

SUB Main()
    # L'esponente è consentito per l'analisi frazionaria; viene utilizzato il punto.
    # Risultato previsto: 125 (Decimal). result memorizza il risultato dell'espressione; Solo Print
    # lo mostra.

    VAR result = val('1.25e2')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'esponente è consentito per l'analisi frazionaria; viene utilizzato il punto.
- Risultato previsto: 125 (Decimal). result memorizza il risultato dell'espressione; Print lo mostra solo.

### Testo con suffisso estraneo

```vb
# Testo con suffisso estraneo
#
# Analizza l'intera stringa come numero intero o frazione.
#
# Integer, se sei riuscito a smontare Int32; altrimenti Decimal, se era possibile smontare double; altrimenti
# Integer 0. L'input non valido non è distinguibile da un risultato del numero 0. All'interno di Decimal
# Viene utilizzato double, non il tipo finanziario decimal.

SUB Main()
    # A differenza di alcune implementazioni BASIC, il prefisso 50 non viene estratto separatamente.
    # Risultato previsto: 0 (Integer). result memorizza il risultato dell'espressione; Solo Print
    # lo mostra.

    VAR result = val('50 items')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- A differenza di alcune implementazioni BASIC, il prefisso 50 non viene estratto separatamente.
- Risultato previsto: 0 (Integer). result memorizza il risultato dell'espressione; Print lo mostra solo.

---

[ru](API-val) · [en](API-val-en) · [uk](API-val-uk) · [de](API-val-de) · [fr](API-val-fr) · [it](API-val-it) · [es](API-val-es) · [zh-tw](API-val-zh-tw) · [ja](API-val-ja) · [ko](API-val-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

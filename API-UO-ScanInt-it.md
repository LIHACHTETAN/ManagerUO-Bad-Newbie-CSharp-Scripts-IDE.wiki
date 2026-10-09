# UO.ScanInt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trova il primo numero decimal/hex con segno nella stringa, a partire dalla posizione.

## Sintassi esatta

```text
UO.ScanInt(textValue:Any, startValue:Any) -> Integer
```

## Parametri

- `textValue` — SMS tramite ToString. Cerca la prima corrispondenza dell'espressione regolare [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — Integer, posizione zero UTF-16. Limitato a 0..text.Length; non un indice da 1.

## Restituisce

Integer è il primo numero di bit 32 riconosciuto. Non c'è corrispondenza o il numero non va bene: 0; uno zero vero dà anche 0.

## Comportamento

- Regex.Match si applica a Substring(start). Se la prima corrispondenza non riesce a convertire TryStr2Int, i numeri successivi non vengono cercati. La parte frazionaria, ad esempio .5, non è inclusa nel token numerico.
- Uno start negativo diventa 0, start oltre la fine della linea diventa text.Length e il risultato è 0. La linea originale non cambia.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ScanInt

Trova il primo numero decimal/hex con segno nella stringa, a partire dalla posizione.

Regex.Match si applica a Substring(start). Se la prima corrispondenza non riesce a convertire TryStr2Int, i numeri successivi non vengono cercati. La parte frazionaria, ad esempio .5, non è inclusa nel token numerico.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ScanInt`.

#### 2. TryStr2Int

Regex.Match si applica a Substring(start). Se la prima corrispondenza non riesce a convertire TryStr2Int, i numeri successivi non vengono cercati. La parte frazionaria, ad esempio .5, non è inclusa nel token numerico.

Integer è il primo numero di bit 32 riconosciuto. Non c'è corrispondenza o il numero non va bene: 0; uno zero vero dà anche 0.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; funzione `TryStr2Int`.

Uno start negativo diventa 0, start oltre la fine della linea diventa text.Length e il risultato è 0. La linea originale non cambia.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Trova il primo numero decimal/hex con segno nella stringa, a partire dalla posizione.
#
# Integer è il primo numero di bit 32 riconosciuto. Non c'è corrispondenza o il numero non va bene: 0;
# uno zero vero dà anche 0.

Sub Main()
    # Trova il primo numero decimal/hex con segno nella stringa, a partire dalla posizione.

    # Trova il primo numero decimal/hex con segno nella stringa, a partire dalla posizione.
    UO.Print(UO.ScanInt("gold=123", 0))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Trova il primo numero decimal/hex con segno nella stringa, a partire dalla posizione.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Trova il primo numero decimal/hex con segno nella stringa, a partire dalla posizione.
#
# Integer è il primo numero di bit 32 riconosciuto. Non c'è corrispondenza o il numero non va bene: 0;
# uno zero vero dà anche 0.

Sub Main()
    # Regex.Match si applica a Substring(start). Se la prima corrispondenza non viene convertita
    # TryStr2Int, i seguenti numeri non vengono cercati. La parte frazionaria, ad esempio .5, non è inclusa nel token numerico.

    # Regex.Match si applica a Substring(start). Se la prima corrispondenza non riesce a convertire TryStr2Int, i numeri successivi non vengono cercati. La parte frazionaria, ad esempio .5, non è inclusa nel token numerico.
    UO.Print(UO.ScanInt("-7 0xFF", 3))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Regex.Match si applica a Substring(start). Se la prima corrispondenza non riesce a convertire TryStr2Int, i numeri successivi non vengono cercati. La parte frazionaria, ad esempio .5, non è inclusa nel token numerico.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Trova il primo numero decimal/hex con segno nella stringa, a partire dalla posizione.
#
# Integer è il primo numero di bit 32 riconosciuto. Non c'è corrispondenza o il numero non va bene: 0;
# uno zero vero dà anche 0.

Sub Main()
    # Uno start negativo diventa 0, start oltre la fine della linea diventa text.Length e il risultato è 0. Originale
    # la linea non cambia.

    # Uno start negativo diventa 0, start oltre la fine della linea diventa text.Length e il risultato è 0. La linea originale non cambia.
    Dim text = "count=0x20"
    Dim amount = UO.ScanInt(text, 6)
    UO.Print(amount)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Uno start negativo diventa 0, start oltre la fine della linea diventa text.Length e il risultato è 0. La linea originale non cambia.

---

[ru](API-UO-ScanInt) · [en](API-UO-ScanInt-en) · [uk](API-UO-ScanInt-uk) · [de](API-UO-ScanInt-de) · [fr](API-UO-ScanInt-fr) · [it](API-UO-ScanInt-it) · [es](API-UO-ScanInt-es) · [zh-tw](API-UO-ScanInt-zh-tw) · [ja](API-UO-ScanInt-ja) · [ko](API-UO-ScanInt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

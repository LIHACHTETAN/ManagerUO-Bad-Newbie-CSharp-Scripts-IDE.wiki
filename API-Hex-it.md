# Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Formatta un numero intero in testo esadecimale.

## Sintassi esatta

```text
Hex(value:Integer) -> String
```

## Parametri

- `value` — Intero con segno Int32. I valori negativi sono rappresentati dai bit 32 in complemento a due.

## Restituisce

String - numeri 0..9/A..F senza prefisso 0x e senza larghezza minima fissa. Hex(0) dà "0", Hex(-1) - "FFFFFFFF". Questo è testo, non graphic e non serial stesso.

## Comportamento

- Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso.
- Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Register

Formatta un numero intero in testo esadecimale. Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso. Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
            metadata.Add(new NativeSubrutineDefinition("Sin", 1,
                values => new InjectionValue(Math.Sin(BasicDouble(values[0]))), new[] { "radians" },
                new[] { "CALCULATION -> Math.Sin(radians)",
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Register`.

Risultato del comando esterno: String - numeri 0..9/A..F senza prefisso 0x e senza larghezza minima fissa. Hex(0) dà "0", Hex(-1) - "FFFFFFFF". Questo è testo, non graphic e non serial stesso.


## Esempi

### Grafica type come hex

```vb
# Grafica type come hex
#
# Formatta un numero intero in testo esadecimale.
#
# String - numeri 0..9/A..F senza prefisso 0x e senza larghezza minima fissa. Hex(0) dà "0",
# Hex(-1) - "FFFFFFFF". Questo è testo, non graphic e non serial stesso.

SUB Main()
    # 3821 è il valore decimale di 0x0EED.
    # Risultato previsto: stringa EED. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # 3821 è il valore decimale di 0x0EED.
    VAR result = Hex(3821)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 3821 è il valore decimale di 0x0EED.
- Risultato previsto: stringa EED. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Aggiungi prefisso per l'uscita serial

```vb
# Aggiungi prefisso per l'uscita serial
#
# Formatta un numero intero in testo esadecimale.
#
# String - numeri 0..9/A..F senza prefisso 0x e senza larghezza minima fissa. Hex(0) dà "0",
# Hex(-1) - "FFFFFFFF". Questo è testo, non graphic e non serial stesso.

SUB Main()
    # Il prefisso viene aggiunto esplicitamente; numero salva tutti i bit 32.
    # Risultato previsto: stringa 0x40001234. result memorizza il risultato dell'espressione; Print
    # lo mostra solo.

    # Il prefisso viene aggiunto esplicitamente; numero salva tutti i bit 32.
    VAR result = '0x' + Hex(0x40001234)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il prefisso viene aggiunto esplicitamente; numero salva tutti i bit 32.
- Risultato previsto: stringa 0x40001234. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Valore negativo con segno

```vb
# Valore negativo con segno
#
# Formatta un numero intero in testo esadecimale.
#
# String - numeri 0..9/A..F senza prefisso 0x e senza larghezza minima fissa. Hex(0) dà "0",
# Hex(-1) - "FFFFFFFF". Questo è testo, non graphic e non serial stesso.

SUB Main()
    # -1 è rappresentato come le otto cifre hex del bicomplementare Int32.
    # Risultato previsto: stringa FFFFFFFF. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # -1 è rappresentato come le otto cifre hex del bicomplementare Int32.
    VAR result = Hex(-1)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- -1 è rappresentato come le otto cifre hex del bicomplementare Int32.
- Risultato previsto: stringa FFFFFFFF. result memorizza il risultato dell'espressione; Print lo mostra solo.

---

[ru](API-Hex) · [en](API-Hex-en) · [uk](API-Hex-uk) · [de](API-Hex-de) · [fr](API-Hex-fr) · [it](API-Hex-it) · [es](API-Hex-es) · [zh-tw](API-Hex-zh-tw) · [ja](API-Hex-ja) · [ko](API-Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

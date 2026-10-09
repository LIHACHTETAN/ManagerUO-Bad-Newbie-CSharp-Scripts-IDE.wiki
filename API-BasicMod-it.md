# BasicMod

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Calcola il resto di una divisione intera. BASIC utilizza anche l'operatore Mod.

## Sintassi esatta

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```

## Parametri

- `numerator` — L'intero con segno int32 è il dividendo.
- `denominator` — L'intero con segno int32 è un divisore. Lo zero causa l'errore BASIC Mod cannot divide by zero.

## Restituisce

Integer - resto. Il segno del resto diverso da zero coincide con il segno del dividendo. Il divisore -1 dà 0, compreso il minimo int32.

## Comportamento

- Viene calcolato localmente, senza attendere la risposta del server.
- Decimal è memorizzato come double in questa lingua: potrebbe esserci un errore aritmetico binario. Questo non è un tipo finanziario decimale .NET decimal.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. BasicMod

Calcola il resto di una divisione intera. BASIC utilizza anche l'operatore Mod. I rami di errore lanciano NativeSubrutineException: le condizioni sono date nel codice. Viene calcolato localmente, senza attendere la risposta del server. Decimal è memorizzato come double in questa lingua: potrebbe esserci un errore aritmetico binario. Questo non è un tipo finanziario decimale .NET decimal.

```csharp
private static int BasicMod(int numerator, int denominator)
        {
            if (denominator == 0) throw new NativeSubrutineException("BASIC Mod cannot divide by zero.");
            return denominator == -1 ? 0 : numerator % denominator;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicMod`.

Risultato del comando esterno: Integer - resto. Il segno del resto diverso da zero coincide con il segno del dividendo. Il divisore -1 dà 0, compreso il minimo int32.


## Esempi

### Resto della divisione

```vb
# Resto della divisione
#
# Calcola il resto di una divisione intera. BASIC utilizza anche l'operatore Mod.
#
# Integer - resto. Il segno del resto diverso da zero coincide con il segno del dividendo. Il
# divisore -1 dà 0, compreso il minimo int32.

SUB Main()
    # numerator=17, denominator=5: 17=3*5+2.
    # Risultato atteso: 2. value memorizza il valore restituito; Print lo emette solo.

    # numerator=17, denominator=5: 17=3*5+2.
    VAR value = BasicMod(17, 5)
    UO.Print(STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- numerator=17, denominator=5: 17=3*5+2.
- Risultato atteso: 2. value memorizza il valore restituito; Print lo emette solo.

### Dividendo negativo

```vb
# Dividendo negativo
#
# Calcola il resto di una divisione intera. BASIC utilizza anche l'operatore Mod.
#
# Integer - resto. Il segno del resto diverso da zero coincide con il segno del dividendo. Il
# divisore -1 dà 0, compreso il minimo int32.

SUB Main()
    # numerator=-17, denominator=5. Questo è un resto, e non sempre positivo modulo.
    # Risultato atteso: -2. value memorizza il valore restituito; Print lo emette solo.

    # numerator=-17, denominator=5. Questo è un resto, e non sempre positivo modulo.
    VAR value = BasicMod(-17, 5)
    UO.Print(STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- numerator=-17, denominator=5. Questo è un resto, e non sempre positivo modulo.
- Risultato atteso: -2. value memorizza il valore restituito; Print lo emette solo.

### Eseguire l'azione una volta ogni cinque cicli

```vb
# Eseguire l'azione una volta ogni cinque cicli
#
# Calcola il resto di una divisione intera. BASIC utilizza anche l'operatore Mod.
#
# Integer - resto. Il segno del resto diverso da zero coincide con il segno del dividendo. Il
# divisore -1 dà 0, compreso il minimo int32.

SUB Main()
    # numerator=i - numero di iterazione, denominator=5 - punto.
    # I messaggi vengono visualizzati quando i=5 e i=10. Il ciclo è finito e non sposta nulla nel
    # gioco.

    # numerator=i - numero di iterazione, denominator=5 - punto.
    VAR i = 0
    FOR i = 1 TO 10
        IF BasicMod(i, 5) = 0 THEN
            UO.Print('Checkpoint: ' + STR(i))
        END IF
    NEXT
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- numerator=i - numero di iterazione, denominator=5 - punto.
- I messaggi vengono visualizzati quando i=5 e i=10. Il ciclo è finito e non sposta nulla nel gioco.

---

[ru](API-BasicMod) · [en](API-BasicMod-en) · [uk](API-BasicMod-uk) · [de](API-BasicMod-de) · [fr](API-BasicMod-fr) · [it](API-BasicMod-it) · [es](API-BasicMod-es) · [zh-tw](API-BasicMod-zh-tw) · [ja](API-BasicMod-ja) · [ko](API-BasicMod-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

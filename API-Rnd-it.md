# Rnd

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce una frazione pseudo-casuale con controllo di sequenza.

## Sintassi esatta

```text
Rnd() -> Decimal
Rnd(seedMode:Any) -> Decimal
```

## Parametri

- `seedMode` — Numero facoltativo. >0 o assenza - il numero successivo; 0 - ripete l'ultimo (lo crea la prima volta che viene chiamato); <0 - reinizializza la sequenza utilizzando questo valore e restituisce il suo primo numero.

## Restituisce

Decimal nel semiintervallo [0,1): 0 è accettabile, 1 non viene restituito. Questo non è un insieme casuale. La sequenza appartiene all'attuale runtime e non è destinata alla crittografia.

## Comportamento

- Un valore negativo reimposta il generatore ogni volta. Per continuare dopo Rnd(-123), chiamare Rnd() o Rnd(1), anziché nuovamente Rnd(-123).
- Per i numeri interi nell'intervallo inclusivo, utilizzare Random(min,max).

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. BasicRnd

Restituisce una frazione pseudo-casuale con controllo di sequenza. Un valore negativo reimposta il generatore ogni volta. Per continuare dopo Rnd(-123), chiamare Rnd() o Rnd(1), anziché nuovamente Rnd(-123). Per i numeri interi nell'intervallo inclusivo, utilizzare Random(min,max).

```csharp
private double BasicRnd() => BasicRnd(1d);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicRnd`.

#### 2. BasicRnd

Il metodo `BasicRnd` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private double BasicRnd(double seedMode)
        {
            lock (RandomLock)
            {
                if (seedMode < 0d)
                {
                    long bits = BitConverter.DoubleToInt64Bits(seedMode);
                    BasicRandom = new Random(unchecked((int)(bits ^ (bits >> 32))));
                }
                if (seedMode != 0d || !hasRandom)
                {
                    lastRandom = BasicRandom.NextDouble();
                    hasRandom = true;
                }
                return lastRandom;
            }
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicRnd`.

#### 3. Register

Il metodo `Register` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
                    "RESULT -> natural logarithm as Decimal" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Register`.

#### 4. Register

Il metodo `Register` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
                    "ARGUMENT -> position 1 seedMode: BASIC-compatible seed/repetition selector",
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Register`.

Risultato del comando esterno: Decimal nel semiintervallo [0,1): 0 è accettabile, 1 non viene restituito. Questo non è un insieme casuale. La sequenza appartiene all'attuale runtime e non è destinata alla crittografia.


## Esempi

### Nuova frazione casuale

```vb
# Nuova frazione casuale
#
# Restituisce una frazione pseudo-casuale con controllo di sequenza.
#
# Decimal nel semiintervallo [0,1): 0 è accettabile, 1 non viene restituito. Questo non è un
# insieme casuale. La sequenza appartiene all'attuale runtime e non è destinata alla
# crittografia.

SUB Main()
    # Non ci sono argomenti: viene preso l'elemento successivo della sequenza.
    # Il risultato non è inferiore a 0 e rigorosamente inferiore a 1.

    # Non ci sono argomenti: viene preso l'elemento successivo della sequenza.
    VAR value = Rnd()
    UO.Print(CStr(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti: viene preso l'elemento successivo della sequenza.
- Il risultato non è inferiore a 0 e rigorosamente inferiore a 1.

### Ripetere l'ultimo risultato

```vb
# Ripetere l'ultimo risultato
#
# Restituisce una frazione pseudo-casuale con controllo di sequenza.
#
# Decimal nel semiintervallo [0,1): 0 è accettabile, 1 non viene restituito. Questo non è un
# insieme casuale. La sequenza appartiene all'attuale runtime e non è destinata alla
# crittografia.

SUB Main()
    # seedMode=0 ripete il risultato già creato.
    # Il confronto darà come risultato 1 se tra queste righe non ci fosse altra chiamata a Rnd nello
    # stesso runtime.

    # seedMode=0 ripete il risultato già creato.
    VAR first = Rnd()
    VAR same = Rnd(0)
    UO.Print(STR(first = same))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- seedMode=0 ripete il risultato già creato.
- Il confronto darà come risultato 1 se tra queste righe non ci fosse altra chiamata a Rnd nello stesso runtime.

### Sequenza riproducibile

```vb
# Sequenza riproducibile
#
# Restituisce una frazione pseudo-casuale con controllo di sequenza.
#
# Decimal nel semiintervallo [0,1): 0 è accettabile, 1 non viene restituito. Questo non è un
# insieme casuale. La sequenza appartiene all'attuale runtime e non è destinata alla
# crittografia.

SUB Main()
    # -123 ripristina la sequenza; una chiamata senza discussione continua.
    # Il primo e repeated coincideranno. Il ripristino ripetuto non produce second.

    # -123 ripristina la sequenza; una chiamata senza discussione continua.
    VAR first = Rnd(-123)
    VAR second = Rnd()
    VAR repeated = Rnd(-123)
    UO.Print(STR(first = repeated))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- -123 ripristina la sequenza; una chiamata senza discussione continua.
- Il primo e repeated coincideranno. Il ripristino ripetuto non produce second.

---

[ru](API-Rnd) · [en](API-Rnd-en) · [uk](API-Rnd-uk) · [de](API-Rnd-de) · [fr](API-Rnd-fr) · [it](API-Rnd-it) · [es](API-Rnd-es) · [zh-tw](API-Rnd-zh-tw) · [ja](API-Rnd-ja) · [ko](API-Rnd-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

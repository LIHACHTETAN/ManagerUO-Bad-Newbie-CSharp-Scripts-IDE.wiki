# UO.Random

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Sceglie un intero pseudocasuale. Random(min,max) include entrambi gli estremi; la forma precedente Random(max) esclude quello superiore.

## Sintassi esatta

```text
UO.Random(max:Integer) -> Integer
UO.Random(min:Integer, max:Integer) -> Integer
```

## Parametri

- `min` — Limite inferiore, solo con due argomenti. Intero con segno a 32 bit da -2147483648 a 2147483647; deve essere <= max.
- `max` — Due argomenti: limite superiore incluso, qualsiasi Integer con segno. Un argomento: limite superiore escluso, 0..2147483647. Random(0) restituisce 0.

## Restituisce

Integer — un numero scelto, non un valore booleano né un serial. Due argomenti: min <= risultato <= max. Un argomento positivo: 0 <= risultato < max. I valori possono ripetersi.

## Comportamento

- Nessuna forma senza argomenti. Limiti uguali restituiscono quel valore. Limiti invertiti o un unico argomento negativo causano un errore dello script; non vengono scambiati.
- È supportato l’intero intervallo con segno a 32 bit senza overflow di max+1. Per frazioni discrete, dividere interi: Random(0,100)/100.0.
- Il generatore appartiene al runtime dello script; le chiamate simultanee sono sincronizzate. Nessun parametro seed; la funzione è diversa da BASIC Rnd. Salvare il risultato per riutilizzarlo.
- La chiamata è locale: non attende, non muove e non invia pacchetti. Verificare le coordinate casuali; Random(0)=0 non rende valido un indice di un array vuoto.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Random

Restituisce un numero intero casuale. Il nuovo formato UO.Random(min, max) seleziona il numero DA min A max compreso. Viene mantenuta la forma precedente UO.Random(max): seleziona da 0 a max−1. Il risultato può essere memorizzato in una variabile e utilizzato come ritardo, coordinata, indice o condizione.

Moduli registrati:
```text
UO.Random(max:Integer) -> Integer
UO.Random(min:Integer, max:Integer) -> Integer
```

Sono supportate esattamente due forme: UO.Random(max) e UO.Random(min, max). Una chiamata senza argomenti non viene registrata. Per un intervallo "da e a", utilizzare due argomenti.

Frammento testato C#:
```csharp
public int Random(int max)
        {
            lock (randomSync) return random.Next(max);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Random`.

#### 2. Random

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Random(5, 5) restituisce sempre 5. Random(10, 1) segnala un errore di intervallo: i confini non vengono scambiati silenziosamente. Random(-10, -1) è corretto perché −10 è minore di −1.

Frammento testato C#:
```csharp
public int Random(int min, int max)
        {
            if (min > max)
                throw new NativeSubrutineException("UO.Random(min, max): min must not exceed max.");
            if (min == max) return min;
            long count = (long)max - min + 1;
            lock (randomSync)
            {
                if (count <= int.MaxValue)
                    return (int)(min + (long)random.Next((int)count));

                // Inclusive Int32.MaxValue and the full signed range must not
                // overflow. Rejection avoids modulo bias; reuse the four bytes.
                const ulong domain = 1UL << 32;
                ulong limit = domain - domain % (ulong)count;
                uint sample;
                do
                {
                    random.NextBytes(randomRangeBytes);
                    sample = BitConverter.ToUInt32(randomRangeBytes, 0);
                } while (sample >= limit);
                return (int)(min + (long)(sample % (ulong)count));
            }
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Random`.

Integer è un numero intero pseudo-casuale. Con due argomenti min ≤ risultato ≤ max; entrambi i confini possono cadere. Con un argomento positivo, 0 ≤ risultato < max. È accettabile ripetere un numero estratto in precedenza: la squadra non seleziona numeri senza ripetizioni.


## Esempi

### Lanciare un dado

```vb
# Lanciare un dado
#
# Sceglie un intero pseudocasuale. Random(min,max) include entrambi gli estremi; la forma
# precedente Random(max) esclude quello superiore.
#
# Integer — un numero scelto, non un valore booleano né un serial. Due argomenti: min <=
# risultato <= max. Un argomento positivo: 0 <= risultato < max. I valori possono ripetersi.

SUB Main()
    # min=1 e max=6 includono tutti e sei i valori. roll memorizza un’estrazione; STR la converte in
    # testo. Una chiamata successiva può dare lo stesso valore.

    VAR roll = UO.Random(1, 6)
    UO.Print(STR(roll))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- min=1 e max=6 includono tutti e sei i valori. roll memorizza un’estrazione; STR la converte in testo. Una chiamata successiva può dare lo stesso valore.

### Attendere un intervallo casuale

```vb
# Attendere un intervallo casuale
#
# Sceglie un intero pseudocasuale. Random(min,max) include entrambi gli estremi; la forma
# precedente Random(max) esclude quello superiore.
#
# Integer — un numero scelto, non un valore booleano né un serial. Due argomenti: min <=
# risultato <= max. Un argomento positivo: 0 <= risultato < max. I valori possono ripetersi.

SUB Main()
    # min=350 e max=700 sono limiti inclusi in millisecondi. Random calcola delay; UO.Wait(delay)
    # esegue l’attesa. Rispettare il ritardo minimo richiesto dal server.

    VAR delay = UO.Random(350, 700)
    UO.Print(STR(delay))
    UO.Wait(delay)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- min=350 e max=700 sono limiti inclusi in millisecondi. Random calcola delay; UO.Wait(delay) esegue l’attesa. Rispettare il ritardo minimo richiesto dal server.

### Indici precedenti e limiti uguali

```vb
# Indici precedenti e limiti uguali
#
# Sceglie un intero pseudocasuale. Random(min,max) include entrambi gli estremi; la forma
# precedente Random(max) esclude quello superiore.
#
# Integer — un numero scelto, non un valore booleano né un serial. Due argomenti: min <=
# risultato <= max. Un argomento positivo: 0 <= risultato < max. I valori possono ripetersi.

SUB Main()
    # Random(10) dà 0..9, mai 10. Random(7,7) dà sempre 7. Random(-2,2) può dare -2,-1,0,1,2. Ogni
    # espressione è un’estrazione separata.

    VAR index = UO.Random(10)
    VAR fixedValue = UO.Random(7, 7)
    VAR offset = UO.Random(-2, 2)
    UO.Print(STR(index) + ', ' + STR(fixedValue) + ', ' + STR(offset))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Random(10) dà 0..9, mai 10. Random(7,7) dà sempre 7. Random(-2,2) può dare -2,-1,0,1,2. Ogni espressione è un’estrazione separata.

---

[ru](API-UO-Random) · [en](API-UO-Random-en) · [uk](API-UO-Random-uk) · [de](API-UO-Random-de) · [fr](API-UO-Random-fr) · [it](API-UO-Random-it) · [es](API-UO-Random-es) · [zh-tw](API-UO-Random-zh-tw) · [ja](API-UO-Random-ja) · [ko](API-UO-Random-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

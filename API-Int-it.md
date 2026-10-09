# Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Int(value) arrotonda un numero Basic verso meno infinito.

## Sintassi esatta

```text
Int(value:Any) -> Integer
```

## Parametri

- `value` — Un Integer/Decimal o testo numerico obbligatorio. Il separatore è il punto in qualsiasi lingua. Testo non valido, Array, Object e Unit diventano 0; verifica gli input con IsNumeric.

## Restituisce

Integer: floor(value), ad esempio 2.9 -> 2, -2.9 -> -3. Il risultato deve rientrare in Int32 con segno; evita valori non finiti o fuori intervallo. Dopo l’arrotondamento il risultato deve essere finito e compreso tra -2147483648 e 2147483647. NaN, infinito e risultati fuori intervallo generano un errore gestibile con TRY/CATCH; FINALLY viene eseguito. Un’assegnazione fallita conserva il valore precedente. Il numero non viene limitato né sostituito con il minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non valido continua a diventare 0.

## Comportamento

- Calcolo locale senza interrogare il gioco. Omettere l’argomento è un errore. Gli attributi si leggono con UO.Int()/UO.Str(), non Int()/Str(). Int usa BasicDouble e Math.Floor; Str seleziona InternalSubrutines.Str per tipo e formatta indipendentemente dalla lingua.
- Dopo l’arrotondamento il risultato deve essere finito e compreso tra -2147483648 e 2147483647. NaN, infinito e risultati fuori intervallo generano un errore gestibile con TRY/CATCH; FINALLY viene eseguito. Un’assegnazione fallita conserva il valore precedente. Il numero non viene limitato né sostituito con il minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non valido continua a diventare 0.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Register

Int(value) arrotonda per difetto il numero Basic a meno infinito. Entrambe le funzioni vengono valutate localmente senza riferimento al gioco. L'assenza di un argomento è un errore. Int() e Str() non leggono le caratteristiche: a questo scopo vengono utilizzati UO.Int() e UO.Str(). Int passa attraverso BasicDouble e Math.Floor; Str seleziona il corrispondente InternalSubrutines.Str con formattazione indipendente dalla lingua. Dopo l'arrotondamento, il risultato dovrebbe essere definitivo e situato in -2147483648..2147483647. NaN, l'infinito e il superamento di questo intervallo causano un errore di runtime disponibile in TRY/CATCH; FINALLY è in esecuzione. Se si verifica un errore, l'assegnazione non modifica il valore precedente della variabile. Il numero non viene tagliato né sostituito con il minimo Integer. Questa regola è comune per CInt, CLng, Int e Fix; il testo errato viene convertito in 0 secondo la stessa regola.

```csharp
                    "RESULT -> rounded Decimal value" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Int", (Func<InjectionValue, int>)(value => BasicInteger(Math.Floor(BasicDouble(value)), "Int"))));
            metadata.Add(new NativeSubrutineDefinition("Fix", (Func<InjectionValue, int>)(value => BasicInteger(Math.Truncate(BasicDouble(value)), "Fix"))));
            metadata.Add(new NativeSubrutineDefinition("CInt", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CInt"))));
            metadata.Add(new NativeSubrutineDefinition("CDbl", 1,
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Register`.

Risultato del comando esterno: Integer: floor(value), ad esempio 2.9 -> 2, -2.9 -> -3. Il numero arrotondato deve rientrare nel segno Int32; non utilizzare infinito, NaN e overrange. Dopo l'arrotondamento, il risultato dovrebbe essere definitivo e situato in -2147483648..2147483647. NaN, l'infinito e il superamento di questo intervallo causano un errore di runtime disponibile in TRY/CATCH; FINALLY è in esecuzione. Se si verifica un errore, l'assegnazione non modifica il valore precedente della variabile. Il numero non viene tagliato né sostituito con il minimo Integer. Questa regola è comune per CInt, CLng, Int e Fix; il testo errato viene convertito in 0 secondo la stessa regola.


## Esempi

### Int — 1

```vb
# Int — 1
#
# Int(value) arrotonda un numero Basic verso meno infinito.
#
# Integer: floor(value), ad esempio 2.9 -> 2, -2.9 -> -3. Il risultato deve rientrare in Int32
# con segno; evita valori non finiti o fuori intervallo. Dopo l’arrotondamento il risultato deve
# essere finito e compreso tra -2147483648 e 2147483647. NaN, infinito e risultati fuori
# intervallo generano un errore gestibile con TRY/CATCH; FINALLY viene eseguito. Un’assegnazione
# fallita conserva il valore precedente. Il numero non viene limitato né sostituito con il
# minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non valido continua a diventare 0.

SUB Main()
    # value=2.9. L’arrotondamento verso il basso dà Integer 2, restituito da Main.

    RETURN Int(2.9)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value=2.9. L’arrotondamento verso il basso dà Integer 2, restituito da Main.

### Int — 2

```vb
# Int — 2
#
# Int(value) arrotonda un numero Basic verso meno infinito.
#
# Integer: floor(value), ad esempio 2.9 -> 2, -2.9 -> -3. Il risultato deve rientrare in Int32
# con segno; evita valori non finiti o fuori intervallo. Dopo l’arrotondamento il risultato deve
# essere finito e compreso tra -2147483648 e 2147483647. NaN, infinito e risultati fuori
# intervallo generano un errore gestibile con TRY/CATCH; FINALLY viene eseguito. Un’assegnazione
# fallita conserva il valore precedente. Il numero non viene limitato né sostituito con il
# minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non valido continua a diventare 0.

SUB Main()
    # value=-2.9. L’arrotondamento verso il basso dà -3, mentre il troncamento verso zero darebbe
    # -2. Main restituisce Integer -3.

    VAR value = -2.9
    RETURN Int(value)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value=-2.9. L’arrotondamento verso il basso dà -3, mentre il troncamento verso zero darebbe -2. Main restituisce Integer -3.

### Int — 3

```vb
# Int — 3
#
# Int(value) arrotonda un numero Basic verso meno infinito.
#
# Integer: floor(value), ad esempio 2.9 -> 2, -2.9 -> -3. Il risultato deve rientrare in Int32
# con segno; evita valori non finiti o fuori intervallo. Dopo l’arrotondamento il risultato deve
# essere finito e compreso tra -2147483648 e 2147483647. NaN, infinito e risultati fuori
# intervallo generano un errore gestibile con TRY/CATCH; FINALLY viene eseguito. Un’assegnazione
# fallita conserva il valore precedente. Il numero non viene limitato né sostituito con il
# minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non valido continua a diventare 0.

SUB Main()
    # WholeUnits riceve total=27, size=5. size<=0 restituisce 0; altrimenti Int(total/size)
    # arrotonda 5.4 verso il basso. Main restituisce 5 unità complete. Funzione e parametri sono
    # definiti interamente.

    RETURN WholeUnits(27,5)
END SUB

SUB WholeUnits(total,size)
    IF size <= 0 THEN
        RETURN 0
    END IF
    RETURN Int(total/size)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- WholeUnits riceve total=27, size=5. size<=0 restituisce 0; altrimenti Int(total/size) arrotonda 5.4 verso il basso. Main restituisce 5 unità complete. Funzione e parametri sono definiti interamente.

---

[ru](API-Int) · [en](API-Int-en) · [uk](API-Int-uk) · [de](API-Int-de) · [fr](API-Int-fr) · [it](API-Int-it) · [es](API-Int-es) · [zh-tw](API-Int-zh-tw) · [ja](API-Int-ja) · [ko](API-Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

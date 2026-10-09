# CInt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Arrotonda a un intero, per esempio un ritardo calcolato o un limite di oggetti.

## Sintassi esatta

```text
CInt(value:Any) -> Integer
```

## Parametri

- `value` — Un Integer/Decimal o String numerico obbligatorio, con punto ed esponente facoltativo indipendentemente dalla lingua. "0x0EED" non è numerico qui. Testo non valido, Array, Object e Unit diventano 0. Verifica l’input con IsNumeric.

## Restituisce

Integer con segno a 32 bit: i valori a metà si allontanano da zero, 2.5 -> 3, -2.5 -> -3. CInt e CLng hanno la stessa implementazione; CLng non crea 64 bit. Usa valori finiti il cui risultato arrotondato rientra in -2147483648..2147483647. Non è un Boolean. Dopo l’arrotondamento il risultato deve essere finito e compreso tra -2147483648 e 2147483647. NaN, infinito e risultati fuori intervallo generano un errore gestibile con TRY/CATCH; FINALLY viene eseguito. Un’assegnazione fallita conserva il valore precedente. Il numero non viene limitato né sostituito con il minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non valido continua a diventare 0.

## Comportamento

- Calcolo locale senza pacchetti, bersagli o azioni di gioco. BasicDouble legge prima il testo numerico indipendentemente dalla lingua. Le regole del motore differiscono da VB.NET. Decimal contiene double; CInt/CLng arrotondano le metà lontano da zero.
- Dopo l’arrotondamento il risultato deve essere finito e compreso tra -2147483648 e 2147483647. NaN, infinito e risultati fuori intervallo generano un errore gestibile con TRY/CATCH; FINALLY viene eseguito. Un’assegnazione fallita conserva il valore precedente. Il numero non viene limitato né sostituito con il minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non valido continua a diventare 0.

### Funzioni interne: dalla chiamata al risultato

Calcolo locale senza pacchetti, bersagli o azioni di gioco. BasicDouble legge prima il testo numerico indipendentemente dalla lingua. Le regole del motore differiscono da VB.NET. Decimal contiene double; CInt/CLng arrotondano le metà lontano da zero.

#### 1. BasicDouble

Un Integer/Decimal o String numerico obbligatorio, con punto ed esponente facoltativo indipendentemente dalla lingua. "0x0EED" non è numerico qui. Testo non valido, Array, Object e Unit diventano 0. Verifica l’input con IsNumeric.

Decimal / double

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicDouble`.

#### 2. Register

Arrotonda a un intero, per esempio un ritardo calcolato o un limite di oggetti.

Integer con segno a 32 bit: i valori a metà si allontanano da zero, 2.5 -> 3, -2.5 -> -3. CInt e CLng hanno la stessa implementazione; CLng non crea 64 bit. Usa valori finiti il cui risultato arrotondato rientra in -2147483648..2147483647. Non è un Boolean.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Register`.

#### 3. BasicInteger

Dopo l’arrotondamento il risultato deve essere finito e compreso tra -2147483648 e 2147483647. NaN, infinito e risultati fuori intervallo generano un errore gestibile con TRY/CATCH; FINALLY viene eseguito. Un’assegnazione fallita conserva il valore precedente. Il numero non viene limitato né sostituito con il minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non valido continua a diventare 0.

Integer / TRY / CATCH / FINALLY

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicInteger`.




## Esempi

### CInt — 1

```vb
# CInt — 1
#
# Arrotonda a un intero, per esempio un ritardo calcolato o un limite di oggetti.
#
# Integer con segno a 32 bit: i valori a metà si allontanano da zero, 2.5 -> 3, -2.5 -> -3. CInt
# e CLng hanno la stessa implementazione; CLng non crea 64 bit. Usa valori finiti il cui
# risultato arrotondato rientra in -2147483648..2147483647. Non è un Boolean. Dopo
# l’arrotondamento il risultato deve essere finito e compreso tra -2147483648 e 2147483647. NaN,
# infinito e risultati fuori intervallo generano un errore gestibile con TRY/CATCH; FINALLY
# viene eseguito. Un’assegnazione fallita conserva il valore precedente. Il numero non viene
# limitato né sostituito con il minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non
# valido continua a diventare 0.

SUB Main()
    # value=2.5. Main restituisce Integer 3 arrotondando lontano da zero, non 2 con arrotondamento
    # al pari.

    RETURN CInt(2.5)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value=2.5. Main restituisce Integer 3 arrotondando lontano da zero, non 2 con arrotondamento al pari.

### CInt — 2

```vb
# CInt — 2
#
# Arrotonda a un intero, per esempio un ritardo calcolato o un limite di oggetti.
#
# Integer con segno a 32 bit: i valori a metà si allontanano da zero, 2.5 -> 3, -2.5 -> -3. CInt
# e CLng hanno la stessa implementazione; CLng non crea 64 bit. Usa valori finiti il cui
# risultato arrotondato rientra in -2147483648..2147483647. Non è un Boolean. Dopo
# l’arrotondamento il risultato deve essere finito e compreso tra -2147483648 e 2147483647. NaN,
# infinito e risultati fuori intervallo generano un errore gestibile con TRY/CATCH; FINALLY
# viene eseguito. Un’assegnazione fallita conserva il valore precedente. Il numero non viene
# limitato né sostituito con il minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non
# valido continua a diventare 0.

SUB Main()
    # offset=-2.5 è uno spostamento di coordinata con segno. Main restituisce -3 senza muovere il
    # personaggio.

    VAR offset = -2.5
    RETURN CInt(offset)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- offset=-2.5 è uno spostamento di coordinata con segno. Main restituisce -3 senza muovere il personaggio.

### CInt — 3

```vb
# CInt — 3
#
# Arrotonda a un intero, per esempio un ritardo calcolato o un limite di oggetti.
#
# Integer con segno a 32 bit: i valori a metà si allontanano da zero, 2.5 -> 3, -2.5 -> -3. CInt
# e CLng hanno la stessa implementazione; CLng non crea 64 bit. Usa valori finiti il cui
# risultato arrotondato rientra in -2147483648..2147483647. Non è un Boolean. Dopo
# l’arrotondamento il risultato deve essere finito e compreso tra -2147483648 e 2147483647. NaN,
# infinito e risultati fuori intervallo generano un errore gestibile con TRY/CATCH; FINALLY
# viene eseguito. Un’assegnazione fallita conserva il valore precedente. Il numero non viene
# limitato né sostituito con il minimo Integer. Vale per CInt, CLng, Int e Fix; il testo non
# valido continua a diventare 0.

SUB Main()
    # ReadDelay riceve secondsText="0.35". IsNumeric verifica la scrittura, CDbl legge i secondi.
    # Testo non valido, NaN o valori fuori da 0.1..5 secondi danno -1. Altrimenti moltiplica per
    # 1000 e arrotonda: Main restituisce 350 millisecondi. Prepara un ritardo senza attendere.

    RETURN ReadDelay("0.35")
END SUB

SUB ReadDelay(secondsText)
    IF NOT IsNumeric(secondsText) THEN
        RETURN -1
    END IF
    VAR seconds = CDbl(secondsText)
    IF CStr(seconds) = "NaN" OR seconds < 0.1 OR seconds > 5 THEN
        RETURN -1
    END IF
    RETURN CInt(seconds * 1000)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ReadDelay riceve secondsText="0.35". IsNumeric verifica la scrittura, CDbl legge i secondi. Testo non valido, NaN o valori fuori da 0.1..5 secondi danno -1. Altrimenti moltiplica per 1000 e arrotonda: Main restituisce 350 millisecondi. Prepara un ritardo senza attendere.

---

[ru](API-CInt) · [en](API-CInt-en) · [uk](API-CInt-uk) · [de](API-CInt-de) · [fr](API-CInt-fr) · [it](API-CInt-it) · [es](API-CInt-es) · [zh-tw](API-CInt-zh-tw) · [ja](API-CInt-ja) · [ko](API-CInt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

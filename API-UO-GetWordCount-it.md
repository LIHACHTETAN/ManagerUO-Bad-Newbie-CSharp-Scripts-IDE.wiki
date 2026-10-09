# UO.GetWordCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Conta i campi non vuoti per controllare il numero di coordinate o limitare un ciclo su una lista.

## Sintassi esatta

```text
UO.GetWordCount(value:String) -> Integer
UO.GetWordCount(value:String, delimiter:String) -> Integer
```

## Parametri

- `value` — Stringa di ingresso. Analizza solo questo testo; non legge autonomamente diario, file, equipaggiamento o mondo.
- `delimiter` — Separatore facoltativo. Assente, "" o un solo spazio " " indica tutti gli spazi Unicode, incluse tabulazioni e nuove righe. Altrimenti è una sequenza completa esatta: "::" significa due due punti consecutivi. Le parti vuote vengono eliminate, quelle non vuote non vengono rifilate.

## Restituisce

Integer: numero di parti non vuote. Testo vuoto o soli separatori danno 0. È un contatore, non un Boolean: anche 2 è valido; verificare count > 0 o il numero esatto richiesto.

## Comportamento

- Operazione locale, senza pacchetti o azioni di gioco. GetWord/UO.GetWord e GetWordCount/UO.GetWordCount condividono rispettivamente la stessa implementazione. Ogni chiamata divide di nuovo tutto il testo. Conservare il conteggio prima del ciclo; per grandi analisi ripetute usare campi già salvati in un array. Non è CSV: le virgolette non proteggono i separatori e le colonne vuote scompaiono.
- [GetWord](API-GetWord-it) · [GetWordCount](API-GetWordCount-it) · [IsNumeric](API-IsNumeric-it)

### Funzioni interne: dalla chiamata al risultato

Operazione locale, senza pacchetti o azioni di gioco. GetWord/UO.GetWord e GetWordCount/UO.GetWordCount condividono rispettivamente la stessa implementazione. Ogni chiamata divide di nuovo tutto il testo. Conservare il conteggio prima del ciclo; per grandi analisi ripetute usare campi già salvati in un array. Non è CSV: le virgolette non proteggono i separatori e le colonne vuote scompaiono.

#### 1. SplitWords

Stringa di ingresso. Analizza solo questo testo; non legge autonomamente diario, file, equipaggiamento o mondo. Separatore facoltativo. Assente, "" o un solo spazio " " indica tutti gli spazi Unicode, incluse tabulazioni e nuove righe. Altrimenti è una sequenza completa esatta: "::" significa due due punti consecutivi. Le parti vuote vengono eliminate, quelle non vuote non vengono rifilate.

String[]

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `SplitWords`.

#### 2. GetWordCount

Separatore facoltativo. Assente, "" o un solo spazio " " indica tutti gli spazi Unicode, incluse tabulazioni e nuove righe. Altrimenti è una sequenza completa esatta: "::" significa due due punti consecutivi. Le parti vuote vengono eliminate, quelle non vuote non vengono rifilate.

Integer: numero di parti non vuote. Testo vuoto o soli separatori danno 0. È un contatore, non un Boolean: anche 2 è valido; verificare count > 0 o il numero esatto richiesto.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `GetWordCount`.




## Esempi

### UO.GetWordCount — 1

```vb
# UO.GetWordCount — 1
#
# Conta i campi non vuoti per controllare il numero di coordinate o limitare un ciclo su una
# lista.
#
# Integer: numero di parti non vuote. Testo vuoto o soli separatori danno 0. È un contatore, non
# un Boolean: anche 2 è valido; verificare count > 0 o il numero esatto richiesto.

SUB Main()
    # HasPoint riceve "1445 1690 0". Esattamente tre parole numeriche danno 1, altrimenti 0.
    # Controlla solo il formato, non mappa, limiti delle coordinate o percorribilità. GetWordCount
    # dà 3; la funzione di esempio produce il Boolean.
    # HasPoint rifiuta anche NaN e infiniti che IsNumeric può accettare. Frazioni finite ammesse;
    # prima del movimento verificare separatamente coordinate intere di gioco.

    RETURN HasPoint("1445 1690 0")
END SUB

SUB HasPoint(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN 0
    END IF
    VAR i = 0
    WHILE i < 3
        IF NOT IsNumeric(UO.GetWord(text, i)) THEN
            RETURN 0
        END IF
        VAR value = CStr(CDbl(UO.GetWord(text, i)))
        IF value = "NaN" OR value = "Infinity" OR value = "-Infinity" THEN
            RETURN 0
        END IF
        i = i + 1
    WEND
    RETURN 1
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- HasPoint riceve "1445 1690 0". Esattamente tre parole numeriche danno 1, altrimenti 0. Controlla solo il formato, non mappa, limiti delle coordinate o percorribilità. GetWordCount dà 3; la funzione di esempio produce il Boolean.
- HasPoint rifiuta anche NaN e infiniti che IsNumeric può accettare. Frazioni finite ammesse; prima del movimento verificare separatamente coordinate intere di gioco.

### UO.GetWordCount — 2

```vb
# UO.GetWordCount — 2
#
# Conta i campi non vuoti per controllare il numero di coordinate o limitare un ciclo su una
# lista.
#
# Integer: numero di parti non vuote. Testo vuoto o soli separatori danno 0. È un contatore, non
# un Boolean: anche 2 è valido; verificare count > 0 o il numero esatto richiesto.

SUB Main()
    # JoinPriorities conta una volta le tre parti non vuote di "mage||tank|archer|", percorre 0..2 e
    # restituisce "mage > tank > archer". | iniziali, finali o ripetuti non creano priorità.

    RETURN JoinPriorities("mage||tank|archer|")
END SUB

SUB JoinPriorities(names)
    VAR count = UO.GetWordCount(names, "|")
    VAR i = 0
    VAR result = ""
    WHILE i < count
        IF i > 0 THEN
            result = result + " > "
        END IF
        result = result + UO.GetWord(names, i, "|")
        i = i + 1
    WEND
    RETURN result
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- JoinPriorities conta una volta le tre parti non vuote di "mage||tank|archer|", percorre 0..2 e restituisce "mage > tank > archer". | iniziali, finali o ripetuti non creano priorità.

### UO.GetWordCount — 3

```vb
# UO.GetWordCount — 3
#
# Conta i campi non vuoti per controllare il numero di coordinate o limitare un ciclo su una
# lista.
#
# Integer: numero di parti non vuote. Testo vuoto o soli separatori danno 0. È un contatore, non
# un Boolean: anche 2 è valido; verificare count > 0 o il numero esatto richiesto.

SUB Main()
    # CountPlaces riceve "Britain::Bank:west::". :: produce due campi eliminando quello finale
    # vuoto: risultato 2. Il singolo : in Bank:west non separa. È un formato di configurazione
    # personale, non un elenco integrato di città.

    RETURN CountPlaces("Britain::Bank:west::")
END SUB

SUB CountPlaces(text)
    RETURN UO.GetWordCount(text, "::")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- CountPlaces riceve "Britain::Bank:west::". :: produce due campi eliminando quello finale vuoto: risultato 2. Il singolo : in Bank:west non separa. È un formato di configurazione personale, non un elenco integrato di città.

---

[ru](API-UO-GetWordCount) · [en](API-UO-GetWordCount-en) · [uk](API-UO-GetWordCount-uk) · [de](API-UO-GetWordCount-de) · [fr](API-UO-GetWordCount-fr) · [it](API-UO-GetWordCount-it) · [es](API-UO-GetWordCount-es) · [zh-tw](API-UO-GetWordCount-zh-tw) · [ja](API-UO-GetWordCount-ja) · [ko](API-UO-GetWordCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

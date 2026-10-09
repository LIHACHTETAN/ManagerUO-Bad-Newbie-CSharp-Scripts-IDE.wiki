# UO.GetWord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Estrae una parola o un campo dal testo, utile per coordinate, priorità e impostazioni salvate dello script.

## Sintassi esatta

```text
UO.GetWord(value:String, wordIndex:Integer) -> String
UO.GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```

## Parametri

- `value` — Stringa di ingresso. Analizza solo questo testo; non legge autonomamente diario, file, equipaggiamento o mondo.
- `wordIndex` — Indice intero da 0: 0 è la prima parola, 1 la seconda. Indici negativi o almeno pari al numero di parole restituiscono una stringa vuota.
- `delimiter` — Separatore facoltativo. Assente, "" o un solo spazio " " indica tutti gli spazi Unicode, incluse tabulazioni e nuove righe. Altrimenti è una sequenza completa esatta: "::" significa due due punti consecutivi. Le parti vuote vengono eliminate, quelle non vuote non vengono rifilate.

## Restituisce

String: parte non vuota scelta, oppure "" per indice assente. È testo, non ID, type o numero; per un numero verificare IsNumeric e convertire separatamente.

## Comportamento

- Operazione locale, senza pacchetti o azioni di gioco. GetWord/UO.GetWord e GetWordCount/UO.GetWordCount condividono rispettivamente la stessa implementazione. Ogni chiamata divide di nuovo tutto il testo. Conservare il conteggio prima del ciclo; per grandi analisi ripetute usare campi già salvati in un array. Non è CSV: le virgolette non proteggono i separatori e le colonne vuote scompaiono.
- [GetWord](API-GetWord-it) · [GetWordCount](API-GetWordCount-it) · [IsNumeric](API-IsNumeric-it)

### Funzioni interne: dalla chiamata al risultato

Operazione locale, senza pacchetti o azioni di gioco. GetWord/UO.GetWord e GetWordCount/UO.GetWordCount condividono rispettivamente la stessa implementazione. Ogni chiamata divide di nuovo tutto il testo. Conservare il conteggio prima del ciclo; per grandi analisi ripetute usare campi già salvati in un array. Non è CSV: le virgolette non proteggono i separatori e le colonne vuote scompaiono.

#### 1. SplitWords

Stringa di ingresso. Analizza solo questo testo; non legge autonomamente diario, file, equipaggiamento o mondo. Separatore facoltativo. Assente, "" o un solo spazio " " indica tutti gli spazi Unicode, incluse tabulazioni e nuove righe. Altrimenti è una sequenza completa esatta: "::" significa due due punti consecutivi. Le parti vuote vengono eliminate, quelle non vuote non vengono rifilate.

String[]

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `SplitWords`.

#### 2. GetWord

Indice intero da 0: 0 è la prima parola, 1 la seconda. Indici negativi o almeno pari al numero di parole restituiscono una stringa vuota.

String: parte non vuota scelta, oppure "" per indice assente. È testo, non ID, type o numero; per un numero verificare IsNumeric e convertire separatamente.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `GetWord`.




## Esempi

### UO.GetWord — 1

```vb
# UO.GetWord — 1
#
# Estrae una parola o un campo dal testo, utile per coordinate, priorità e impostazioni salvate
# dello script.
#
# String: parte non vuota scelta, oppure "" per indice assente. È testo, non ID, type o numero;
# per un numero verificare IsNumeric e convertire separatamente.

SUB Main()
    # ReadX riceve "move   1445 1690", controlla tre parole e move. Indice 1 sceglie X; IsNumeric
    # verifica il testo, CInt restituisce 1445. Analizza solo una configurazione, senza muovere il
    # personaggio. Input errato: -1.
    # ReadX richiede anche X intero in 0..65535 prima di CInt; rifiuta NaN, infinito e frazioni. Qui
    # Y non viene controllato.

    RETURN ReadX("move   1445 1690")
END SUB

SUB ReadX(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN -1
    END IF
    IF UO.GetWord(text, 0) <> "move" THEN
        RETURN -1
    END IF
    VAR xText = UO.GetWord(text, 1)
    IF NOT IsNumeric(xText) THEN
        RETURN -1
    END IF
    VAR x = CDbl(xText)
    IF CStr(x) = "NaN" OR x < 0 OR x > 65535 THEN
        RETURN -1
    END IF
    IF x <> Fix(x) THEN
        RETURN -1
    END IF
    RETURN CInt(x)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ReadX riceve "move   1445 1690", controlla tre parole e move. Indice 1 sceglie X; IsNumeric verifica il testo, CInt restituisce 1445. Analizza solo una configurazione, senza muovere il personaggio. Input errato: -1.
- ReadX richiede anche X intero in 0..65535 prima di CInt; rifiuta NaN, infinito e frazioni. Qui Y non viene controllato.

### UO.GetWord — 2

```vb
# UO.GetWord — 2
#
# Estrae una parola o un campo dal testo, utile per coordinate, priorità e impostazioni salvate
# dello script.
#
# String: parte non vuota scelta, oppure "" per indice assente. È testo, non ID, type o numero;
# per un numero verificare IsNumeric e convertire separatamente.

SUB Main()
    # PriorityAt riceve "mage||tank|archer|" e index=1. | elimina le parti vuote: risultato tank.
    # Nomi liberi, senza registrare ClassMask o controllare vestiti. Usare le stesse regole per
    # contare e scegliere.

    RETURN PriorityAt("mage||tank|archer|", 1)
END SUB

SUB PriorityAt(names, index)
    RETURN UO.GetWord(names, index, "|")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- PriorityAt riceve "mage||tank|archer|" e index=1. | elimina le parti vuote: risultato tank. Nomi liberi, senza registrare ClassMask o controllare vestiti. Usare le stesse regole per contare e scegliere.

### UO.GetWord — 3

```vb
# UO.GetWord — 3
#
# Estrae una parola o un campo dal testo, utile per coordinate, priorità e impostazioni salvate
# dello script.
#
# String: parte non vuota scelta, oppure "" per indice assente. È testo, non ID, type o numero;
# per un numero verificare IsNumeric e convertire separatamente.

SUB Main()
    # ReadPlace divide "Britain::Bank:west" con ::. Indice 1 restituisce Bank:west, conservando il
    # singolo due punti. Senza esattamente due parti non vuote, restituisce "". Gli spazi intorno
    # restano.

    RETURN ReadPlace("Britain::Bank:west")
END SUB

SUB ReadPlace(text)
    IF UO.GetWordCount(text, "::") <> 2 THEN
        RETURN ""
    END IF
    RETURN UO.GetWord(text, 1, "::")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ReadPlace divide "Britain::Bank:west" con ::. Indice 1 restituisce Bank:west, conservando il singolo due punti. Senza esattamente due parti non vuote, restituisce "". Gli spazi intorno restano.

---

[ru](API-UO-GetWord) · [en](API-UO-GetWord-en) · [uk](API-UO-GetWord-uk) · [de](API-UO-GetWord-de) · [fr](API-UO-GetWord-fr) · [it](API-UO-GetWord-it) · [es](API-UO-GetWord-es) · [zh-tw](API-UO-GetWord-zh-tw) · [ja](API-UO-GetWord-ja) · [ko](API-UO-GetWord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

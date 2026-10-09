# UO.ConColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Imposta lo hue UO dei successivi messaggi di sistema di questo runtime.

## Sintassi esatta

```text
UO.ConColor(color:Any) -> Unit
```

## Parametri

- `color` — Hue UO, non RGB. Numero o stringa esadecimale; vengono usati i 16 bit meno significativi. Non è un graphic/type. Gli esempi scelgono 0x0044.

## Restituisce

Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False, un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

## Comportamento

- Influisce sui successivi UO.ClientPrint, UO.AddToJournal e UO.AddToSystemJournal. Non ricolora righe precedenti, non cambia SpeechHue del profilo né UO.Print senza colore. Non c’è un getter del colore precedente: conservare lo hue normale in una variabile.
- [UO.Print](API-UO-Print-it) · [UO.CharPrint](API-UO-CharPrint-it) · [UO.Say](API-UO-Say-it) · [UO.ConColor](API-UO-ConColor-it)

### Funzioni interne: dalla chiamata al risultato

Imposta lo hue UO dei successivi messaggi di sistema di questo runtime.

#### 1. ConColor

Hue UO, non RGB. Numero o stringa esadecimale; vengono usati i 16 bit meno significativi. Non è un graphic/type. Gli esempi scelgono 0x0044.

Influisce sui successivi UO.ClientPrint, UO.AddToJournal e UO.AddToSystemJournal. Non ricolora righe precedenti, non cambia SpeechHue del profilo né UO.Print senza colore. Non c’è un getter del colore precedente: conservare lo hue normale in una variabile.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ConColor`.

#### 2. SystemMessage

Influisce sui successivi UO.ClientPrint, UO.AddToJournal e UO.AddToSystemJournal. Non ricolora righe precedenti, non cambia SpeechHue del profilo né UO.Print senza colore. Non c’è un getter del colore precedente: conservare lo hue normale in una variabile.

Usa il colore di sistema di questo runtime: inizialmente 0x0440, modificabile con UO.ConColor. La voce è locale; il nome non implica un invio al server.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SystemMessage`.




## Esempi

### UO.ConColor — 1

```vb
# UO.ConColor — 1
#
# Imposta lo hue UO dei successivi messaggi di sistema di questo runtime.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # 0x0044 diventa il colore della prossima riga di sistema. ConColor non stampa nulla.

    UO.ConColor(0x0044)
    UO.AddToSystemJournal("Notice")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0044 diventa il colore della prossima riga di sistema. ConColor non stampa nulla.

### UO.ConColor — 2

```vb
# UO.ConColor — 2
#
# Imposta lo hue UO dei successivi messaggi di sistema di questo runtime.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # Print semplice mantiene 0x03B2, mentre AddToJournal usa 0x0044. Entrambi i messaggi sono
    # locali.

    UO.ConColor(0x0044)
    UO.Print("Normal Print color")
    UO.AddToJournal("System color")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Print semplice mantiene 0x03B2, mentre AddToJournal usa 0x0044. Entrambi i messaggi sono locali.

### UO.ConColor — 3

```vb
# UO.ConColor — 3
#
# Imposta lo hue UO dei successivi messaggi di sistema di questo runtime.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # usualHue=0x0440 è un colore normale scelto esplicitamente, non un valore precedente letto. TRY
    # usa temporaneamente 0x0035; FINALLY ripristina usualHue e la riga seguente torna al colore
    # normale.

    VAR usualHue = 0x0440
    UO.ConColor(usualHue)
    TRY
        UO.ConColor(0x0035)
        UO.AddToSystemJournal("Temporary warning")
    FINALLY
        UO.ConColor(usualHue)
    END TRY
    UO.AddToSystemJournal("Normal messages again")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- usualHue=0x0440 è un colore normale scelto esplicitamente, non un valore precedente letto. TRY usa temporaneamente 0x0035; FINALLY ripristina usualHue e la riga seguente torna al colore normale.

---

[ru](API-UO-ConColor) · [en](API-UO-ConColor-en) · [uk](API-UO-ConColor-uk) · [de](API-UO-ConColor-de) · [fr](API-UO-ConColor-fr) · [it](API-UO-ConColor-it) · [es](API-UO-ConColor-es) · [zh-tw](API-UO-ConColor-zh-tw) · [ja](API-UO-ConColor-ja) · [ko](API-UO-ConColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

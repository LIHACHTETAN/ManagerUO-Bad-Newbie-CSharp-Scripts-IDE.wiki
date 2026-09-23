# CBool

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Basic](Basic-Language-Manual)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trasforma un numero in una condizione, per esempio se una quantità è diversa da zero.

## Sintassi esatta

```text
CBool(value:Any) -> Integer
```

## Parametri

- `value` — Un Integer/Decimal o String numerico obbligatorio, con punto ed esponente facoltativo indipendentemente dalla lingua. "0x0EED" non è numerico qui. Testo non valido, Array, Object e Unit diventano 0. Verifica l’input con IsNumeric.

## Restituisce

Integer 1 se il numero convertito è diverso da zero, altrimenti 0; anche i negativi danno 1. True/False significano 1/0: IF flag, flag = True e flag = 1 sono validi. Il testo "true" non è il letterale True e dà 0. NaN/Infinity danno 1: non è una verifica numerica.

## Comportamento

- Calcolo locale senza pacchetti, bersagli o azioni di gioco. BasicDouble legge prima il testo numerico indipendentemente dalla lingua. Le regole del motore differiscono da VB.NET. Decimal contiene double; CInt/CLng arrotondano le metà lontano da zero.

### Funzioni interne: dalla chiamata al risultato

Calcolo locale senza pacchetti, bersagli o azioni di gioco. BasicDouble legge prima il testo numerico indipendentemente dalla lingua. Le regole del motore differiscono da VB.NET. Decimal contiene double; CInt/CLng arrotondano le metà lontano da zero.

#### 1. BasicDouble

Un Integer/Decimal o String numerico obbligatorio, con punto ed esponente facoltativo indipendentemente dalla lingua. "0x0EED" non è numerico qui. Testo non valido, Array, Object e Unit diventano 0. Verifica l’input con IsNumeric.

Decimal / double

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicDouble`.

#### 2. Register

Trasforma un numero in una condizione, per esempio se una quantità è diversa da zero.

Integer 1 se il numero convertito è diverso da zero, altrimenti 0; anche i negativi danno 1. True/False significano 1/0: IF flag, flag = True e flag = 1 sono validi. Il testo "true" non è il letterale True e dà 0. NaN/Infinity danno 1: non è una verifica numerica.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Register`.




## Esempi

### CBool — 1

```vb
# CBool — 1
#
# Trasforma un numero in una condizione, per esempio se una quantità è diversa da zero.
#
# Integer 1 se il numero convertito è diverso da zero, altrimenti 0; anche i negativi danno 1.
# True/False significano 1/0: IF flag, flag = True e flag = 1 sono validi. Il testo "true" non è
# il letterale True e dà 0. NaN/Infinity danno 1: non è una verifica numerica.

SUB Main()
    # Integer 1 se il numero convertito è diverso da zero, altrimenti 0; anche i negativi danno 1.
    # True/False significano 1/0: IF flag, flag = True e flag = 1 sono validi. Il testo "true" non è
    # il letterale True e dà 0. NaN/Infinity danno 1: non è una verifica numerica.

    RETURN CBool(-5)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Integer 1 se il numero convertito è diverso da zero, altrimenti 0; anche i negativi danno 1. True/False significano 1/0: IF flag, flag = True e flag = 1 sono validi. Il testo "true" non è il letterale True e dà 0. NaN/Infinity danno 1: non è una verifica numerica.

### CBool — 2

```vb
# CBool — 2
#
# Trasforma un numero in una condizione, per esempio se una quantità è diversa da zero.
#
# Integer 1 se il numero convertito è diverso da zero, altrimenti 0; anche i negativi danno 1.
# True/False significano 1/0: IF flag, flag = True e flag = 1 sono validi. Il testo "true" non è
# il letterale True e dà 0. NaN/Infinity danno 1: non è una verifica numerica.

SUB Main()
    # String "true" non è numerico: CBool restituisce 0. Passa True senza virgolette (1) o un
    # confronto numerico.

    RETURN CBool("true")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- String "true" non è numerico: CBool restituisce 0. Passa True senza virgolette (1) o un confronto numerico.

### CBool — 3

```vb
# CBool — 3
#
# Trasforma un numero in una condizione, per esempio se una quantità è diversa da zero.
#
# Integer 1 se il numero convertito è diverso da zero, altrimenti 0; anche i negativi danno 1.
# True/False significano 1/0: IF flag, flag = True e flag = 1 sono validi. Il testo "true" non è
# il letterale True e dà 0. NaN/Infinity danno 1: non è una verifica numerica.

SUB Main()
    # NeedRefill riceve current=2, minimum=5. current < minimum è vero, CBool dà 1. Main confronta
    # con True e restituisce 1. Sostituisci le quantità con i tuoi dati caricati; la funzione non
    # legge né sposta oggetti.

    IF NeedRefill(2,5) = True THEN
        RETURN 1
    END IF
    RETURN 0
END SUB

SUB NeedRefill(current,minimum)
    RETURN CBool(current < minimum)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- NeedRefill riceve current=2, minimum=5. current < minimum è vero, CBool dà 1. Main confronta con True e restituisce 1. Sostituisci le quantità con i tuoi dati caricati; la funzione non legge né sposta oggetti.

[Русский](API-CBool) · [English](API-CBool-en) · [Українська](API-CBool-uk) · [Français](API-CBool-fr) · [Deutsch](API-CBool-de) · [Italiano](API-CBool-it) · [Español](API-CBool-es) · [繁體中文](API-CBool-zh-tw) · [日本語](API-CBool-ja) · [한국어](API-CBool-ko)

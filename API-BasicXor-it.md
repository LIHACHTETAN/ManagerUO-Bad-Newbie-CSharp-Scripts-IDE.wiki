# BasicXor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

OR logico esclusivo di due condizioni numeriche. Questa non è una maschera XOR bit a bit.

## Sintassi esatta

```text
BasicXor(left:Any, right:Any) -> Integer
```

## Parametri

- `left` — Il numero Integer/Decimal o una stringa numerica con un punto e un esponente opzionale, come "-1.25e2". La conversione è indipendente dalla lingua dell'interfaccia. La stringa non riconosciuta, Unit, Array e Object vengono convertite in 0. Per l'input dell'utente, controllare prima IsNumeric.
- `right` — Il numero Integer/Decimal o una stringa numerica con un punto e un esponente opzionale, come "-1.25e2". La conversione è indipendente dalla lingua dell'interfaccia. La stringa non riconosciuta, Unit, Array e Object vengono convertite in 0. Per l'input dell'utente, controllare prima IsNumeric.

## Restituisce

Integer 1 quando esattamente uno dei due argomenti convertiti è diverso da zero. Negli altri casi 0. BasicXor(2,4)=0: entrambi gli argomenti sono veri, il risultato bit a bit 6 non è qui.

## Comportamento

- Viene calcolato localmente, senza attendere la risposta del server.
- Decimal è memorizzato come double in questa lingua: potrebbe esserci un errore aritmetico binario. Questo non è un tipo finanziario decimale .NET decimal.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. BasicXor

OR logico esclusivo di due condizioni numeriche. Questa non è una maschera XOR bit a bit. Viene calcolato localmente, senza attendere la risposta del server. Decimal è memorizzato come double in questa lingua: potrebbe esserci un errore aritmetico binario. Questo non è un tipo finanziario decimale .NET decimal.

```csharp
private static int BasicXor(InjectionValue left, InjectionValue right)
            => (BasicDouble(left) != 0) ^ (BasicDouble(right) != 0) ? 1 : 0;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicXor`.

Il risultato del comando esterno è: Integer 1 quando esattamente uno dei due argomenti convertiti è diverso da zero. Negli altri casi 0. BasicXor(2,4)=0: entrambi gli argomenti sono veri, il risultato bit a bit 6 non è qui.


## Esempi

### Una vera condizione

```vb
# Una vera condizione
#
# OR logico esclusivo di due condizioni numeriche. Questa non è una maschera XOR bit a bit.
#
# Integer 1 quando esattamente uno dei due argomenti convertiti è diverso da zero. Negli altri
# casi 0. BasicXor(2,4)=0: entrambi gli argomenti sono veri, il risultato bit a bit 6 non è qui.

SUB Main()
    # left=1 è vero, right=0 è falso.
    # Risultato atteso: 1. value memorizza il valore restituito; Print lo emette solo.

    # left=1 è vero, right=0 è falso.
    VAR value = BasicXor(1, 0)
    UO.Print(STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- left=1 è vero, right=0 è falso.
- Risultato atteso: 1. value memorizza il valore restituito; Print lo emette solo.

### Due numeri diversi da zero

```vb
# Due numeri diversi da zero
#
# OR logico esclusivo di due condizioni numeriche. Questa non è una maschera XOR bit a bit.
#
# Integer 1 quando esattamente uno dei due argomenti convertiti è diverso da zero. Negli altri
# casi 0. BasicXor(2,4)=0: entrambi gli argomenti sono veri, il risultato bit a bit 6 non è qui.

SUB Main()
    # Entrambi i valori sono considerati veri.
    # Risultato atteso: 0. value memorizza il valore restituito; Print lo emette solo.

    # Entrambi i valori sono considerati veri.
    VAR value = BasicXor(2, 4)
    UO.Print(STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Entrambi i valori sono considerati veri.
- Risultato atteso: 0. value memorizza il valore restituito; Print lo emette solo.

### Consenti esattamente una modalità

```vb
# Consenti esattamente una modalità
#
# OR logico esclusivo di due condizioni numeriche. Questa non è una maschera XOR bit a bit.
#
# Integer 1 quando esattamente uno dei due argomenti convertiti è diverso da zero. Negli altri
# casi 0. BasicXor(2,4)=0: entrambi gli argomenti sono veri, il risultato bit a bit 6 non è qui.

SUB Main()
    # left=buyMode e right=sellMode sono flag di script.
    # Entrambi 0 o entrambi diversi da zero rientrano in ELSE; la funzione non attiva un acquisto o
    # una vendita.

    # left=buyMode e right=sellMode sono flag di script.
    VAR buyMode = 1
    VAR sellMode = 0
    IF BasicXor(buyMode, sellMode) THEN
        UO.Print('Exactly one mode enabled')
    ELSE
        UO.Print('Choose one mode')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- left=buyMode e right=sellMode sono flag di script.
- Entrambi 0 o entrambi diversi da zero rientrano in ELSE; la funzione non attiva un acquisto o una vendita.

---

[ru](API-BasicXor) · [en](API-BasicXor-en) · [uk](API-BasicXor-uk) · [de](API-BasicXor-de) · [fr](API-BasicXor-fr) · [it](API-BasicXor-it) · [es](API-BasicXor-es) · [zh-tw](API-BasicXor-zh-tw) · [ja](API-BasicXor-ja) · [ko](API-BasicXor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

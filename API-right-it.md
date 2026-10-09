# right

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce la parte della stringa dalla fine.

## Sintassi esatta

```text
right(str:String, length:Integer) -> String
```

## Parametri

- `str` — Testo di origine.
- `length` — Numero di unità UTF-16. Un valore negativo viene sostituito da 0; troppo grande è limitato dalla lunghezza della corda.

## Restituisce

String - parte selezionata. length<=0 restituisce una stringa vuota; con length>=Len(str) viene restituito l'intero testo sorgente.

## Comportamento

- Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso.
- Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Right

Restituisce la parte della stringa dalla fine. Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso. Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

```csharp
public static string Right(string str, int length)
        {
            if (str == null) str = string.Empty;
            length = Math.Max(0, length);
            length = str.Length < length ? str.Length : length;

            return str.Substring(str.Length - length, length);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; funzione `Right`.

Risultato del comando esterno: String - parte selezionata. length<=0 restituisce una stringa vuota; con length>=Len(str) viene restituito l'intero testo sorgente.


## Esempi

### Seleziona tre personaggi

```vb
# Seleziona tre personaggi
#
# Restituisce la parte della stringa dalla fine.
#
# String - parte selezionata. length<=0 restituisce una stringa vuota; con length>=Len(str)
# viene restituito l'intero testo sorgente.

SUB Main()
    # str="abcdef", length=3; la lettura viene dalla fine.
    # Risultato previsto: stringa def. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # str="abcdef", length=3; la lettura viene dalla fine.
    VAR result = right('abcdef', 3)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- str="abcdef", length=3; la lettura viene dalla fine.
- Risultato previsto: stringa def. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Lunghezza più lunga del testo

```vb
# Lunghezza più lunga del testo
#
# Restituisce la parte della stringa dalla fine.
#
# String - parte selezionata. length<=0 restituisce una stringa vuota; con length>=Len(str)
# viene restituito l'intero testo sorgente.

SUB Main()
    # length=100 è limitato a tre simboli disponibili.
    # Risultato previsto: stringa abc. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # length=100 è limitato a tre simboli disponibili.
    VAR result = right('abc', 100)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- length=100 è limitato a tre simboli disponibili.
- Risultato previsto: stringa abc. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Quantità nulla

```vb
# Quantità nulla
#
# Restituisce la parte della stringa dalla fine.
#
# String - parte selezionata. length<=0 restituisce una stringa vuota; con length>=Len(str)
# viene restituito l'intero testo sorgente.

SUB Main()
    # Zero indica la parte vuota, non l'intera stringa.
    # Risultato previsto: stringa vuota. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # Zero indica la parte vuota, non l'intera stringa.
    VAR result = right('abc', 0)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Zero indica la parte vuota, non l'intera stringa.
- Risultato previsto: stringa vuota. result memorizza il risultato dell'espressione; Print lo mostra solo.

---

[ru](API-right) · [en](API-right-en) · [uk](API-right-uk) · [de](API-right-de) · [fr](API-right-fr) · [it](API-right-it) · [es](API-right-es) · [zh-tw](API-right-zh-tw) · [ja](API-right-ja) · [ko](API-right-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

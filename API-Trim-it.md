# Trim

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove i caratteri di spazio bianco finali da entrambi i lati.

## Sintassi esatta

```text
Trim(value:String) -> String
```

## Parametri

- `value` — Stringa di origine; la variabile originale non viene modificata.

## Restituisce

String - testo convertito. Una riga vuota rimane vuota. La modifica del caso utilizza le regole invariant Unicode; Trim/LTrim/RTrim rimuovono Unicode whitespace, preservando gli spazi all'interno del testo.

## Comportamento

- Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso.
- Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Register

Rimuove i caratteri di spazio bianco finali da entrambi i lati. Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso. Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UCase", (Func<string, string>)(value => (value ?? string.Empty).ToUpperInvariant())));
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
            metadata.Add(new NativeSubrutineDefinition("RTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimEnd())));
            metadata.Add(new NativeSubrutineDefinition("InStr", (Func<string, string, int>)BasicInStr));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Register`.

Risultato del comando esterno: String - testo convertito. Una riga vuota rimane vuota. La modifica del caso utilizza le regole invariant Unicode; Trim/LTrim/RTrim rimuovono Unicode whitespace, preservando gli spazi all'interno del testo.


## Esempi

### Converti testo

```vb
# Converti testo
#
# Rimuove i caratteri di spazio bianco finali da entrambi i lati.
#
# String - testo convertito. Una riga vuota rimane vuota. La modifica del caso utilizza le
# regole invariant Unicode; Trim/LTrim/RTrim rimuovono Unicode whitespace, preservando gli spazi
# all'interno del testo.

SUB Main()
    # value contiene il testo sorgente mostrato.
    # Risultato atteso: 'text'. result memorizza il risultato dell'espressione; Print lo mostra
    # solo.

    # value contiene il testo sorgente mostrato.
    VAR result = Trim('  text  ')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value contiene il testo sorgente mostrato.
- Risultato atteso: 'text'. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Gestisci il valore vuoto

```vb
# Gestisci il valore vuoto
#
# Rimuove i caratteri di spazio bianco finali da entrambi i lati.
#
# String - testo convertito. Una riga vuota rimane vuota. La modifica del caso utilizza le
# regole invariant Unicode; Trim/LTrim/RTrim rimuovono Unicode whitespace, preservando gli spazi
# all'interno del testo.

SUB Main()
    # Una stringa vuota è accettabile.
    # Risultato previsto: stringa vuota. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # Una stringa vuota è accettabile.
    VAR result = Trim('')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Una stringa vuota è accettabile.
- Risultato previsto: stringa vuota. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Controlla senza modificare la variabile originale

```vb
# Controlla senza modificare la variabile originale
#
# Rimuove i caratteri di spazio bianco finali da entrambi i lati.
#
# String - testo convertito. Una riga vuota rimane vuota. La modifica del caso utilizza le
# regole invariant Unicode; Trim/LTrim/RTrim rimuovono Unicode whitespace, preservando gli spazi
# all'interno del testo.

SUB Main()
    # Il risultato della funzione viene confrontato con la stringa prevista, inclusi eventuali spazi
    # rimanenti.
    # Risultato atteso: 1. result memorizza il risultato dell'espressione; Print lo mostra solo.

    # Il risultato della funzione viene confrontato con la stringa prevista, inclusi eventuali spazi rimanenti.
    VAR result = Trim('  text  ') = 'text'
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il risultato della funzione viene confrontato con la stringa prevista, inclusi eventuali spazi rimanenti.
- Risultato atteso: 1. result memorizza il risultato dell'espressione; Print lo mostra solo.

---

[ru](API-Trim) · [en](API-Trim-en) · [uk](API-Trim-uk) · [de](API-Trim-de) · [fr](API-Trim-fr) · [it](API-Trim-it) · [es](API-Trim-es) · [zh-tw](API-Trim-zh-tw) · [ja](API-Trim-ja) · [ko](API-Trim-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

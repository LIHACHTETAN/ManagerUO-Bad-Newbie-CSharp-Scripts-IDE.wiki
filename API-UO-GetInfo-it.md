# UO.GetInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce il nome del carattere solo per il selettore esatto character.

## Sintassi esatta

```text
UO.GetInfo(arg:String) -> String
```

## Parametri

- `arg` — String. Il valore esatto con distinzione tra maiuscole e minuscole character chiama GetName("self"); qualsiasi altro valore non è riconosciuto.

## Restituisce

String - il nome del tuo personaggio per character; stringa letterale UNKNOWN per tutti gli altri argomenti. Se non è presente alcun carattere, il nome potrebbe essere vuoto.

## Comportamento

- Il confronto StringComparison.Ordinal fa distinzione tra maiuscole e minuscole. È supportato solo il selettore character. Il comando non effettua richieste di rete: legge il nome dal modello di carattere locale. La finestra FillInfoWindow è controllata separatamente.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetInfo

Restituisce il nome del carattere solo per il selettore esatto character. Il confronto StringComparison.Ordinal fa distinzione tra maiuscole e minuscole. È supportato solo il selettore character. Il comando non effettua richieste di rete: legge il nome dal modello di carattere locale. La finestra FillInfoWindow è controllata separatamente.

```csharp
private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");

            return "UNKNOWN";
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetInfo`.

Risultato del comando esterno: String - il nome del tuo personaggio per character; stringa letterale UNKNOWN per tutti gli altri argomenti. Se non è presente alcun carattere, il nome potrebbe essere vuoto.


## Esempi

### Nome del personaggio

```vb
# Nome del personaggio
#
# Restituisce il nome del carattere solo per il selettore esatto character.
#
# String - il nome del tuo personaggio per character; stringa letterale UNKNOWN per tutti gli
# altri argomenti. Se non è presente alcun carattere, il nome potrebbe essere vuoto.

SUB Main()
    # Il letterale esatto character legge self.

    # Il letterale esatto character legge self.
    VAR name = UO.GetInfo('character')
    UO.Print(name)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il letterale esatto character legge self.

### Registro diverso

```vb
# Registro diverso
#
# Restituisce il nome del carattere solo per il selettore esatto character.
#
# String - il nome del tuo personaggio per character; stringa letterale UNKNOWN per tutti gli
# altri argomenti. Se non è presente alcun carattere, il nome potrebbe essere vuoto.

SUB Main()
    # Character non corrisponde e restituisce UNKNOWN.

    # Character non corrisponde e restituisce UNKNOWN.
    VAR value = UO.GetInfo('Character')
    UO.Print(value)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Character non corrisponde e restituisce UNKNOWN.

### Selettore sconosciuto

```vb
# Selettore sconosciuto
#
# Restituisce il nome del carattere solo per il selettore esatto character.
#
# String - il nome del tuo personaggio per character; stringa letterale UNKNOWN per tutti gli
# altri argomenti. Se non è presente alcun carattere, il nome potrebbe essere vuoto.

SUB Main()
    # profile non è supportato da questa implementazione.

    # profile non è supportato da questa implementazione.
    VAR value = UO.GetInfo('profile')
    UO.Print(value)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- profile non è supportato da questa implementazione.

---

[ru](API-UO-GetInfo) · [en](API-UO-GetInfo-en) · [uk](API-UO-GetInfo-uk) · [de](API-UO-GetInfo-de) · [fr](API-UO-GetInfo-fr) · [it](API-UO-GetInfo-it) · [es](API-UO-GetInfo-es) · [zh-tw](API-UO-GetInfo-zh-tw) · [ja](API-UO-GetInfo-ja) · [ko](API-UO-GetInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

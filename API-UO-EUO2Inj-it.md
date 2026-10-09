# UO.EUO2Inj

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Decodifica la notazione letterale EasyUO nella radice 26 con A=0.

## Sintassi esatta

```text
UO.EUO2Inj(easyValue:Any) -> String
```

## Parametri

- `easyValue` — Stringa/valore EasyUO. Le lettere vengono convertite in maiuscolo; i caratteri non alfabetici vengono saltati.

## Restituisce

String — hex-stringa Injection del risultante serial.

## Comportamento

- Calcola in sequenza value=value*26+(letter-A). L'accumulatore uint esegue unchecked, quindi l'overflow avvolge i bit 32. Una stringa vuota e una stringa senza lettere danno 0. Non cerca nessun oggetto nel mondo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. EUO2Inj

Decodifica la notazione della lettera EasyUO nella base 26 con A=0. Calcola in sequenza value=value*26+(letter-A). L'accumulatore uint esegue unchecked, quindi l'overflow è avvolto attorno ai bit 32. Una stringa vuota e una stringa senza lettere danno 0. Non cerca nessun oggetto nel mondo.

```csharp
public string EUO2Inj(InjectionValue easyValue)
        {
            uint value = 0;
            foreach (char c in easyValue.ToString().ToUpperInvariant())
            {
                if (c < 'A' || c > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(c - 'A'));
            }
            return NumberConversions.ToHex(unchecked((int)value));
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `EUO2Inj`.

Risultato del comando esterno: String - hex-stringa Injection dello serial ricevuto.


## Esempi

### Valore di una sola lettera

```vb
# Valore di una sola lettera
#
# Decodifica la notazione letterale EasyUO nella radice 26 con A=0.
#
# String — hex-stringa Injection del risultante serial.

SUB Main()
    # B codifica il numero 1.

    # B codifica il numero 1.
    VAR value = UO.EUO2Inj('B')
    UO.Print(CStr(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- B codifica il numero 1.

### Caratteri non letterali

```vb
# Caratteri non letterali
#
# Decodifica la notazione letterale EasyUO nella radice 26 con A=0.
#
# String — hex-stringa Injection del risultante serial.

SUB Main()
    # Il caso non è importante; Il trattino e il punto esclamativo vengono saltati.

    # Il caso non è importante; Il trattino e il punto esclamativo vengono saltati.
    VAR value = UO.EUO2Inj('b-!')
    UO.Print(CStr(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il caso non è importante; Il trattino e il punto esclamativo vengono saltati.

### Voce nulla

```vb
# Voce nulla
#
# Decodifica la notazione letterale EasyUO nella radice 26 con A=0.
#
# String — hex-stringa Injection del risultante serial.

SUB Main()
    # A codifica zero; il risultato non indica l'oggetto trovato.

    # A codifica zero; il risultato non indica l'oggetto trovato.
    VAR value = UO.EUO2Inj('A')
    UO.Print(CStr(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- A codifica zero; il risultato non indica l'oggetto trovato.

---

[ru](API-UO-EUO2Inj) · [en](API-UO-EUO2Inj-en) · [uk](API-UO-EUO2Inj-uk) · [de](API-UO-EUO2Inj-de) · [fr](API-UO-EUO2Inj-fr) · [it](API-UO-EUO2Inj-it) · [es](API-UO-EUO2Inj-es) · [zh-tw](API-UO-EUO2Inj-zh-tw) · [ja](API-UO-EUO2Inj-ja) · [ko](API-UO-EUO2Inj-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

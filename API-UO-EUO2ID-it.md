# UO.EUO2ID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Decodifica la notazione letterale EasyUO nella radice 26 con A=0.

## Sintassi esatta

```text
UO.EUO2ID(EUO:Any) -> Any
```

## Parametri

- `EUO` — Stringa/valore EasyUO. Le lettere vengono convertite in maiuscolo; i caratteri non alfabetici vengono saltati.

## Restituisce

Integer: valore numerico 32-bit ricevuto; questa non è una stringa hex.

## Comportamento

- Calcola in sequenza value=value*26+(letter-A). L'accumulatore uint esegue unchecked, quindi l'overflow avvolge i bit 32. Una stringa vuota e una stringa senza lettere danno 0. Non cerca nessun oggetto nel mondo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Decodifica la notazione della lettera EasyUO nella base 26 con A=0. Calcola in sequenza value=value*26+(letter-A). L'accumulatore uint esegue unchecked, quindi l'overflow è avvolto attorno ai bit 32. Una stringa vuota e una stringa senza lettere danno 0. Non cerca nessun oggetto nel mondo.

```csharp
case "euo2id":
                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. DecodeEasyUoId

Il metodo `DecodeEasyUoId` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private static int DecodeEasyUoId(string easyValue)
        {
            uint value = 0;
            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())
            {
                if (character < 'A' || character > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(character - 'A'));
            }
            return unchecked((int)value);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `DecodeEasyUoId`.

Risultato del comando esterno: Integer - il valore numerico 32-bit risultante; questa non è una stringa hex.


## Esempi

### Valore di una sola lettera

```vb
# Valore di una sola lettera
#
# Decodifica la notazione letterale EasyUO nella radice 26 con A=0.
#
# Integer: valore numerico 32-bit ricevuto; questa non è una stringa hex.

SUB Main()
    # B codifica il numero 1.

    # B codifica il numero 1.
    VAR value = UO.EUO2ID('B')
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
# Integer: valore numerico 32-bit ricevuto; questa non è una stringa hex.

SUB Main()
    # Il caso non è importante; Il trattino e il punto esclamativo vengono saltati.

    # Il caso non è importante; Il trattino e il punto esclamativo vengono saltati.
    VAR value = UO.EUO2ID('b-!')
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
# Integer: valore numerico 32-bit ricevuto; questa non è una stringa hex.

SUB Main()
    # A codifica zero; il risultato non indica l'oggetto trovato.

    # A codifica zero; il risultato non indica l'oggetto trovato.
    VAR value = UO.EUO2ID('A')
    UO.Print(CStr(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- A codifica zero; il risultato non indica l'oggetto trovato.

---

[ru](API-UO-EUO2ID) · [en](API-UO-EUO2ID-en) · [uk](API-UO-EUO2ID-uk) · [de](API-UO-EUO2ID-de) · [fr](API-UO-EUO2ID-fr) · [it](API-UO-EUO2ID-it) · [es](API-UO-EUO2ID-es) · [zh-tw](API-UO-EUO2ID-zh-tw) · [ja](API-UO-EUO2ID-ja) · [ko](API-UO-EUO2ID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

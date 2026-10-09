# CStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Converte il valore dello script in testo.

## Sintassi esatta

```text
CStr(value:Any) -> String
```

## Parametri

- `value` — Qualsiasi valore di BASIC: numero, String, Array, Object o Unit.

## Restituisce

String: i numeri vengono formattati indipendentemente dalla lingua Windows, con un punto nelle frazioni; la linea viene salvata. Array collega il testo degli elementi con il simbolo |, Object dà il nome del tipo di oggetto, Unit dà il testo <unit>. Questa è una rappresentazione di output, non una serializzazione reversibile di array.

## Comportamento

- La formattazione dei numeri è indipendente dalla localizzazione. Per uno hex esplicito senza prefisso, utilizzare Hex.
- Separatore | all'interno degli elementi dell'array non viene eseguito l'escape. Per archiviare dati strutturati, utilizzare campi espliciti anziché analizzare CStr(Array).
- Una matrice circolare (contenente se stessa direttamente o indirettamente) e la nidificazione di più di livelli 256 provocano un errore di script. È accettabile lo stesso array annidato con due elementi indipendenti.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Register

Converte il valore dello script in testo. La formattazione dei numeri è indipendente dalla localizzazione. Per uno hex esplicito senza prefisso, utilizzare Hex. Separatore | all'interno degli elementi dell'array non viene eseguito l'escape. Per archiviare dati strutturati, utilizzare campi espliciti anziché analizzare CStr(Array). Una matrice circolare (che contiene se stessa direttamente o indirettamente) e la nidificazione di più livelli 256 causano un errore di script. È accettabile lo stesso array annidato con due elementi indipendenti.

```csharp
            metadata.Add(new NativeSubrutineDefinition("CLng", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CLng"))));
            metadata.Add(new NativeSubrutineDefinition("CStr", (Func<InjectionValue, string>)(value => value.ToString())));
            metadata.Add(new NativeSubrutineDefinition("CBool", (Func<InjectionValue, int>)(value => BasicDouble(value) != 0 ? 1 : 0)));
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Register`.

Risultato del comando esterno: String: i numeri vengono formattati indipendentemente dalla lingua Windows, con un punto alle frazioni; la linea viene salvata. Array collega il testo degli elementi con il simbolo |, Object dà il nome del tipo di oggetto, Unit dà il testo <unit>. Questa è una rappresentazione di output, non una serializzazione reversibile di array.


## Esempi

### Numero frazionario in qualsiasi lingua dell'interfaccia

```vb
# Numero frazionario in qualsiasi lingua dell'interfaccia
#
# Converte il valore dello script in testo.
#
# String: i numeri vengono formattati indipendentemente dalla lingua Windows, con un punto nelle
# frazioni; la linea viene salvata. Array collega il testo degli elementi con il simbolo |,
# Object dà il nome del tipo di oggetto, Unit dà il testo <unit>. Questa è una rappresentazione
# di output, non una serializzazione reversibile di array.

SUB Main()
    # value - Decimal. Il separatore decimale è sempre un punto.
    # Risultato previsto: stringa -1.25. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # value - Decimal. Il separatore decimale è sempre un punto.
    VAR result = CStr(-1.25)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value - Decimal. Il separatore decimale è sempre un punto.
- Risultato previsto: stringa -1.25. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Componi un messaggio con un numero

```vb
# Componi un messaggio con un numero
#
# Converte il valore dello script in testo.
#
# String: i numeri vengono formattati indipendentemente dalla lingua Windows, con un punto nelle
# frazioni; la linea viene salvata. Array collega il testo degli elementi con il simbolo |,
# Object dà il nome del tipo di oggetto, Unit dà il testo <unit>. Questa è una rappresentazione
# di output, non una serializzazione reversibile di array.

SUB Main()
    # CStr converte Integer per connettersi alla firma.
    # Risultato previsto: stringa Amount: 50. result memorizza il risultato dell'espressione; Print
    # lo mostra solo.

    # CStr converte Integer per connettersi alla firma.
    VAR result = 'Amount: ' + CStr(50)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- CStr converte Integer per connettersi alla firma.
- Risultato previsto: stringa Amount: 50. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Salva la stringa senza analizzarla nuovamente

```vb
# Salva la stringa senza analizzarla nuovamente
#
# Converte il valore dello script in testo.
#
# String: i numeri vengono formattati indipendentemente dalla lingua Windows, con un punto nelle
# frazioni; la linea viene salvata. Array collega il testo degli elementi con il simbolo |,
# Object dà il nome del tipo di oggetto, Unit dà il testo <unit>. Questa è una rappresentazione
# di output, non una serializzazione reversibile di array.

SUB Main()
    # L'input è già String: hex non viene convertito in decimale.
    # Risultato previsto: stringa 0x0EED. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # L'input è già String: hex non viene convertito in decimale.
    VAR result = CStr('0x0EED')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'input è già String: hex non viene convertito in decimale.
- Risultato previsto: stringa 0x0EED. result memorizza il risultato dell'espressione; Print lo mostra solo.

---

[ru](API-CStr) · [en](API-CStr-en) · [uk](API-CStr-uk) · [de](API-CStr-de) · [fr](API-CStr-fr) · [it](API-CStr-it) · [es](API-CStr-es) · [zh-tw](API-CStr-zh-tw) · [ja](API-CStr-ja) · [ko](API-CStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

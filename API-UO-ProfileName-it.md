# UO.ProfileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il nome del profilo corrente.

## Sintassi esatta

```text
UO.ProfileName() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

String — testo del campo bridge.ProfileName; senza dati disponibili è possibile una stringa vuota. Questo non è un segno di connessione e non un ID numerico.

## Comportamento

- ExecuteClientApiCompatibility restituisce bridge.ProfileName senza modificare la selezione del profilo o del server.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge il nome del profilo corrente.

String — testo del campo bridge.ProfileName; senza dati disponibili è possibile una stringa vuota. Questo non è un segno di connessione e non un ID numerico.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge il nome del profilo corrente.
#
# String — testo del campo bridge.ProfileName; senza dati disponibili è possibile una stringa vuota. Questo non lo è
# segno di connessione e non numerico ID.

Sub Main()
    # Legge il nome del profilo corrente.

    # Legge il nome del profilo corrente.
    Dim value = UO.ProfileName()
    UO.Print(value)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge il nome del profilo corrente.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge il nome del profilo corrente.
#
# String — testo del campo bridge.ProfileName; senza dati disponibili è possibile una stringa vuota. Questo non lo è
# segno di connessione e non numerico ID.

Sub Main()
    # ExecuteClientApiCompatibility restituisce bridge.ProfileName senza modificare la selezione del profilo oppure
    # servitore.

    # ExecuteClientApiCompatibility restituisce bridge.ProfileName senza modificare la selezione del profilo o del server.
    Dim value = UO.ProfileName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteClientApiCompatibility restituisce bridge.ProfileName senza modificare la selezione del profilo o del server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge il nome del profilo corrente.
#
# String — testo del campo bridge.ProfileName; senza dati disponibili è possibile una stringa vuota. Questo non lo è
# segno di connessione e non numerico ID.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.ProfileName()
    UO.Wait(500)
    Dim after = UO.ProfileName()
    UO.Print(before = after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-ProfileName) · [en](API-UO-ProfileName-en) · [uk](API-UO-ProfileName-uk) · [de](API-UO-ProfileName-de) · [fr](API-UO-ProfileName-fr) · [it](API-UO-ProfileName-it) · [es](API-UO-ProfileName-es) · [zh-tw](API-UO-ProfileName-zh-tw) · [ja](API-UO-ProfileName-ja) · [ko](API-UO-ProfileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

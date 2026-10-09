# UO.ShardPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il percorso del profilo corrente.

## Sintassi esatta

```text
UO.ShardPath() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

String — testo del campo bridge.CurrentProfilePath; senza dati disponibili è possibile una stringa vuota. Questo non è un segno di connessione e non un ID numerico.

## Comportamento

- ExecuteClientApiCompatibility restituisce bridge.CurrentProfilePath senza modificare la selezione del profilo o del server.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge il percorso del profilo corrente.

String — testo del campo bridge.CurrentProfilePath; senza dati disponibili è possibile una stringa vuota. Questo non è un segno di connessione e non un ID numerico.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge il percorso del profilo corrente.
#
# String — testo del campo bridge.CurrentProfilePath; senza dati disponibili è possibile una stringa vuota.
# Questo non è un segno di connessione e non è un ID numerico.

Sub Main()
    # Legge il percorso del profilo corrente.

    # Legge il percorso del profilo corrente.
    Dim value = UO.ShardPath()
    UO.Print(value)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge il percorso del profilo corrente.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge il percorso del profilo corrente.
#
# String — testo del campo bridge.CurrentProfilePath; senza dati disponibili è possibile una stringa vuota.
# Questo non è un segno di connessione e non è un ID numerico.

Sub Main()
    # ExecuteClientApiCompatibility restituisce bridge.CurrentProfilePath senza modificare la selezione
    # profilo o server.

    # ExecuteClientApiCompatibility restituisce bridge.CurrentProfilePath senza modificare la selezione del profilo o del server.
    Dim value = UO.ShardPath()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteClientApiCompatibility restituisce bridge.CurrentProfilePath senza modificare la selezione del profilo o del server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge il percorso del profilo corrente.
#
# String — testo del campo bridge.CurrentProfilePath; senza dati disponibili è possibile una stringa vuota.
# Questo non è un segno di connessione e non è un ID numerico.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.ShardPath()
    UO.Wait(500)
    Dim after = UO.ShardPath()
    UO.Print(before = after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-ShardPath) · [en](API-UO-ShardPath-en) · [uk](API-UO-ShardPath-uk) · [de](API-UO-ShardPath-de) · [fr](API-UO-ShardPath-fr) · [it](API-UO-ShardPath-it) · [es](API-UO-ShardPath-es) · [zh-tw](API-UO-ShardPath-zh-tw) · [ja](API-UO-ShardPath-ja) · [ko](API-UO-ShardPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

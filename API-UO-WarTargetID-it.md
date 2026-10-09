# UO.WarTargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge serial dell'ultimo bersaglio dell'attacco.

## Sintassi esatta

```text
UO.WarTargetID() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer: serial salvato; 0 significa che serial non è installato. Questo non è Boolean e non graphic/type; uno ID diverso da zero potrebbe non esistere più al mondo.

## Comportamento

- Sorgente del campo: bridge.LastAttack. Il comando non seleziona, utilizza o attacca l'oggetto.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge serial dell'ultimo bersaglio dell'attacco.

Integer: serial salvato; 0 significa che serial non è installato. Questo non è Boolean e non graphic/type; uno ID diverso da zero potrebbe non esistere più al mondo.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge serial dell'ultimo bersaglio dell'attacco.
#
# Integer: serial salvato; 0 significa che serial non è installato. Questo non è Boolean e non
# graphic/type; uno ID diverso da zero potrebbe non esistere più al mondo.

Sub Main()
    # Legge serial dell'ultimo bersaglio dell'attacco.

    # Legge serial dell'ultimo bersaglio dell'attacco.
    Dim id = UO.WarTargetID()
    UO.Print(Hex(id))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge serial dell'ultimo bersaglio dell'attacco.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge serial dell'ultimo bersaglio dell'attacco.
#
# Integer: serial salvato; 0 significa che serial non è installato. Questo non è Boolean e non
# graphic/type; uno ID diverso da zero potrebbe non esistere più al mondo.

Sub Main()
    # Sorgente del campo: bridge.LastAttack. Il comando non seleziona, utilizza o attacca l'oggetto.

    # Sorgente del campo: bridge.LastAttack. Il comando non seleziona, utilizza o attacca l'oggetto.
    Dim id = UO.WarTargetID()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sorgente del campo: bridge.LastAttack. Il comando non seleziona, utilizza o attacca l'oggetto.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge serial dell'ultimo bersaglio dell'attacco.
#
# Integer: serial salvato; 0 significa che serial non è installato. Questo non è Boolean e non
# graphic/type; uno ID diverso da zero potrebbe non esistere più al mondo.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.WarTargetID()
    UO.Wait(500)
    Dim after = UO.WarTargetID()
    UO.Print(before = after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-WarTargetID) · [en](API-UO-WarTargetID-en) · [uk](API-UO-WarTargetID-uk) · [de](API-UO-WarTargetID-de) · [fr](API-UO-WarTargetID-fr) · [it](API-UO-WarTargetID-it) · [es](API-UO-WarTargetID-es) · [zh-tw](API-UO-WarTargetID-zh-tw) · [ja](API-UO-WarTargetID-ja) · [ko](API-UO-WarTargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

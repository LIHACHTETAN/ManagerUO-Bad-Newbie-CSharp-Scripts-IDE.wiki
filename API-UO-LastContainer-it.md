# UO.LastContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge serial dell'ultimo contenitore.

## Sintassi esatta

```text
UO.LastContainer() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer: serial salvato; 0 significa che serial non è installato. Questo non è Boolean e non graphic/type; uno ID diverso da zero potrebbe non esistere più al mondo.

## Comportamento

- Sorgente del campo: _world.LastContainer. Il comando non seleziona, utilizza o attacca l'oggetto.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge serial dell'ultimo contenitore.

Sorgente del campo: _world.LastContainer. Il comando non seleziona, utilizza o attacca l'oggetto.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetLastContainer

Sorgente del campo: _world.LastContainer. Il comando non seleziona, utilizza o attacca l'oggetto.

Integer: serial salvato; 0 significa che serial non è installato. Questo non è Boolean e non graphic/type; uno ID diverso da zero potrebbe non esistere più al mondo.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLastContainer`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge serial dell'ultimo contenitore.
#
# Integer: serial salvato; 0 significa che serial non è installato. Questo non è Boolean e non
# graphic/type; uno ID diverso da zero potrebbe non esistere più al mondo.

Sub Main()
    # Legge serial dell'ultimo contenitore.

    # Legge serial dell'ultimo contenitore.
    Dim id = UO.LastContainer()
    UO.Print(Hex(id))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge serial dell'ultimo contenitore.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge serial dell'ultimo contenitore.
#
# Integer: serial salvato; 0 significa che serial non è installato. Questo non è Boolean e non
# graphic/type; uno ID diverso da zero potrebbe non esistere più al mondo.

Sub Main()
    # Sorgente del campo: _world.LastContainer. Il comando non seleziona, utilizza o attacca l'oggetto.

    # Sorgente del campo: _world.LastContainer. Il comando non seleziona, utilizza o attacca l'oggetto.
    Dim id = UO.LastContainer()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sorgente del campo: _world.LastContainer. Il comando non seleziona, utilizza o attacca l'oggetto.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge serial dell'ultimo contenitore.
#
# Integer: serial salvato; 0 significa che serial non è installato. Questo non è Boolean e non
# graphic/type; uno ID diverso da zero potrebbe non esistere più al mondo.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.LastContainer()
    UO.Wait(500)
    Dim after = UO.LastContainer()
    UO.Print(before = after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-LastContainer) · [en](API-UO-LastContainer-en) · [uk](API-UO-LastContainer-uk) · [de](API-UO-LastContainer-de) · [fr](API-UO-LastContainer-fr) · [it](API-UO-LastContainer-it) · [es](API-UO-LastContainer-es) · [zh-tw](API-UO-LastContainer-zh-tw) · [ja](API-UO-LastContainer-ja) · [ko](API-UO-LastContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.WarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge o interroga la modalità di combattimento del personaggio.

## Sintassi esatta

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```

## Parametri

- `mode` — Integer opzionale: 0 disabilita, qualsiasi valore diverso da zero abilita. Il modulo senza argomenti legge solo.

## Restituisce

Senza argomenti Integer Boolean: 1 - Player attuale in modalità combattimento, 0 - modalità pacifica / no Player. Da mode a Unit non ci sono risultati.

## Comportamento

- WarMode() legge Player.InWarMode localmente. WarMode(mode) chiama GameActions.ToggleWarMode con la modalità selezionata; senza Player la richiesta non viene eseguita.
- Non assegnare il risultato di un modulo con un argomento a una variabile. La rilettura immediata non costituisce una conferma online.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WarMode

Legge o interroga la modalità di combattimento del personaggio.

WarMode() legge Player.InWarMode localmente. WarMode(mode) chiama GameActions.ToggleWarMode con la modalità selezionata; senza Player la richiesta non viene eseguita.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WarMode`.

#### 2. WarMode

WarMode() legge Player.InWarMode localmente. WarMode(mode) chiama GameActions.ToggleWarMode con la modalità selezionata; senza Player la richiesta non viene eseguita.

Senza argomenti Integer Boolean: 1 - Player attuale in modalità combattimento, 0 - modalità pacifica / no Player. Da mode a Unit non ci sono risultati.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WarMode`.

Non assegnare il risultato di un modulo con un argomento a una variabile. La rilettura immediata non costituisce una conferma online.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge o interroga la modalità di combattimento del personaggio.
#
# Senza argomenti Integer Boolean: 1 - Player attuale in modalità combattimento, 0 - modalità pacifica/no
# Player. Da mode a Unit non ci sono risultati.

Sub Main()
    # Legge o interroga la modalità di combattimento del personaggio.

    # Legge o interroga la modalità di combattimento del personaggio.
    Dim active = UO.WarMode()
    UO.Print(active)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge o interroga la modalità di combattimento del personaggio.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge o interroga la modalità di combattimento del personaggio.
#
# Senza argomenti Integer Boolean: 1 - Player attuale in modalità combattimento, 0 - modalità pacifica/no
# Player. Da mode a Unit non ci sono risultati.

Sub Main()
    # WarMode() legge Player.InWarMode localmente. WarMode(mode) chiama GameActions.ToggleWarMode con
    # modalità selezionata; senza Player la richiesta non viene eseguita.

    # WarMode() legge Player.InWarMode localmente. WarMode(mode) chiama GameActions.ToggleWarMode con la modalità selezionata; senza Player la richiesta non viene eseguita.
    UO.WarMode(1)
    UO.Wait(250)
    UO.Print(UO.WarMode())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- WarMode() legge Player.InWarMode localmente. WarMode(mode) chiama GameActions.ToggleWarMode con la modalità selezionata; senza Player la richiesta non viene eseguita.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge o interroga la modalità di combattimento del personaggio.
#
# Senza argomenti Integer Boolean: 1 - Player attuale in modalità combattimento, 0 - modalità pacifica/no
# Player. Da mode a Unit non ci sono risultati.

Sub Main()
    # Non assegnare il risultato di un modulo con un argomento a una variabile. La rilettura immediata non lo è
    # è una conferma di rete.

    # Non assegnare il risultato di un modulo con un argomento a una variabile. La rilettura immediata non costituisce una conferma online.
    Dim before = UO.WarMode()
    UO.WarMode(0)
    UO.Print(before)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non assegnare il risultato di un modulo con un argomento a una variabile. La rilettura immediata non costituisce una conferma online.

---

[ru](API-UO-WarMode) · [en](API-UO-WarMode-en) · [uk](API-UO-WarMode-uk) · [de](API-UO-WarMode-de) · [fr](API-UO-WarMode-fr) · [it](API-UO-WarMode-it) · [es](API-UO-WarMode-es) · [zh-tw](API-UO-WarMode-zh-tw) · [ja](API-UO-WarMode-ja) · [ko](API-UO-WarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.SetWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede la modalità di combattimento o pacifica del personaggio.

## Sintassi esatta

```text
UO.SetWarMode(Value:Any) -> Unit
```

## Parametri

- `Value` — 0 - modalità pacifica; qualsiasi numero intero diverso da zero è la modalità combattimento.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- WarMode passa la modalità a GameActions.ToggleWarMode: 0 disabilita, qualsiasi valore diverso da zero abilita. Senza Player non c'è azione.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede la modalità di combattimento o pacifica del personaggio.

WarMode passa la modalità a GameActions.ToggleWarMode: 0 disabilita, qualsiasi valore diverso da zero abilita. Senza Player non c'è azione.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. WarMode

WarMode passa la modalità a GameActions.ToggleWarMode: 0 disabilita, qualsiasi valore diverso da zero abilita. Senza Player non c'è azione.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WarMode`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede la modalità di combattimento o pacifica del personaggio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede la modalità di combattimento o pacifica del personaggio.

    # Richiede la modalità di combattimento o pacifica del personaggio.
    UO.SetWarMode(1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede la modalità di combattimento o pacifica del personaggio.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede la modalità di combattimento o pacifica del personaggio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # WarMode trasferisce la modalità a GameActions.ToggleWarMode: 0 disabilita qualsiasi valore diverso da zero
    # include. Senza Player non c'è azione.

    # WarMode passa la modalità a GameActions.ToggleWarMode: 0 disabilita, qualsiasi valore diverso da zero abilita. Senza Player non c'è azione.
    UO.SetWarMode(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- WarMode passa la modalità a GameActions.ToggleWarMode: 0 disabilita, qualsiasi valore diverso da zero abilita. Senza Player non c'è azione.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede la modalità di combattimento o pacifica del personaggio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; attesa incorporata
    # nessuna conferma.

    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode viene passato come argomento separato
    UO.SetWarMode(mode)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-SetWarMode) · [en](API-UO-SetWarMode-en) · [uk](API-UO-SetWarMode-uk) · [de](API-UO-SetWarMode-de) · [fr](API-UO-SetWarMode-fr) · [it](API-UO-SetWarMode-it) · [es](API-UO-SetWarMode-es) · [zh-tw](API-UO-SetWarMode-zh-tw) · [ja](API-UO-SetWarMode-ja) · [ko](API-UO-SetWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

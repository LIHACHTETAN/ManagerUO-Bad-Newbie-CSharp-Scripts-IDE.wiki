# UO.InParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Verifica la presenza del gruppo corrente in base allo stato Party del client.

## Sintassi esatta

```text
UO.InParty() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer 1 — in Party è noto un leader diverso da zero serial. Integer 0 - non esiste un leader. Questo non è il numero di partecipanti o l'indice del tuo personaggio nell'elenco.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Questo client controlla Party.Leader, non solo il numero di righe di elenco non vuote. Se l'invito viene accettato, lo stato cambierà dopo l'aggiornamento del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Verifica la presenza del gruppo corrente in base allo stato Party del client.

Moduli registrati:
```text
UO.InParty() -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
case "inparty": return new InjectionValue(bridge.InParty());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. InParty

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `InParty`.

Integer 1 — in Party è noto un leader diverso da zero serial. Integer 0 - non esiste un leader. Questo non è il numero di partecipanti o l'indice del tuo personaggio nell'elenco.


## Esempi

### Script di ramo in base alla disponibilità del gruppo

```vb
# Script di ramo in base alla disponibilità del gruppo
#
# Verifica la presenza del gruppo corrente in base allo stato Party del client.
#
# Integer 1 — in Party è noto un leader diverso da zero serial. Integer 0 - non esiste un leader. Questo non è un numero
# partecipanti e non l'indice del tuo personaggio nell'elenco.

SUB Main()
    # Non ci sono argomenti. Viene controllato il gruppo del personaggio corrente.
    # Il team non crea un gruppo e non accetta l'invito.

    IF UO.InParty() THEN
        UO.Print('Party is active')
    ELSE
        UO.Print('No active party')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti. Viene controllato il gruppo del personaggio corrente.
- Il team non crea un gruppo e non accetta l'invito.

### Salva lo stato una volta

```vb
# Salva lo stato una volta
#
# Verifica la presenza del gruppo corrente in base allo stato Party del client.
#
# Integer 1 — in Party è noto un leader diverso da zero serial. Integer 0 - non esiste un leader. Questo non è un numero
# partecipanti e non l'indice del tuo personaggio nell'elenco.

SUB Main()
    # inParty — numerico Boolean, non il numero di partecipanti.
    # Il riutilizzo di una variabile non rilegge il gruppo modificato.

    VAR inParty = UO.InParty()
    UO.Print('Party 1/0: ' + STR(inParty))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- inParty — numerico Boolean, non il numero di partecipanti.
- Il riutilizzo di una variabile non rilegge il gruppo modificato.

### Attendi l'aggiornamento non più di qualche controllo

```vb
# Attendi l'aggiornamento non più di qualche controllo
#
# Verifica la presenza del gruppo corrente in base allo stato Party del client.
#
# Integer 1 — in Party è noto un leader diverso da zero serial. Integer 0 - non esiste un leader. Questo non è un numero
# partecipanti e non l'indice del tuo personaggio nell'elenco.

SUB Main()
    # Non più di 10 pause su 200 ms; Il ciclo è limitato a circa due secondi più l'esecuzione del comando.
    # L'attesa non invia inviti né garantisce l'appartenenza al gruppo.

    VAR attempts = 0
    WHILE UO.InParty() = 0 AND attempts < 10
        WAIT(200)
        attempts = attempts + 1
    WEND
    IF UO.InParty() THEN
        UO.Print('Party state received')
    ELSE
        UO.Print('Party still absent')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non più di 10 pause su 200 ms; Il ciclo è limitato a circa due secondi più l'esecuzione del comando.
- L'attesa non invia inviti né garantisce l'appartenenza al gruppo.

---

[ru](API-UO-InParty) · [en](API-UO-InParty-en) · [uk](API-UO-InParty-uk) · [de](API-UO-InParty-de) · [fr](API-UO-InParty-fr) · [it](API-UO-InParty-it) · [es](API-UO-InParty-es) · [zh-tw](API-UO-InParty-zh-tw) · [ja](API-UO-InParty-ja) · [ko](API-UO-InParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

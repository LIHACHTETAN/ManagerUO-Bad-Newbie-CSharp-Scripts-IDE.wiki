# UO.IsWaitTargetActive

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla se le risposte preparate rimangono nella coda target.

## Sintassi esatta

```text
UO.IsWaitTargetActive() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer 1 - c'è un bersaglio ritardato non cancellato di un oggetto, tessera o cancellazione della vista successiva; 0 - la coda è vuota. Non ha un cursore aperto; per il cursore utilizzare TargetPresent/Targeting.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letta l'intera coda del client. Se più procedure sono in esecuzione contemporaneamente, vengono prese in considerazione le risposte di ciascuna di esse.
- Zero significa solo che non c'è alcuna risposta in sospeso. Non conferma l'uso riuscito di un'abilità o di un incantesimo sul server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Controlla se le risposte preparate rimangono nella coda target.

Moduli registrati:
```text
UO.IsWaitTargetActive() -> Any
```

Viene letta l'intera coda del client. Se più procedure sono in esecuzione contemporaneamente, vengono prese in considerazione le risposte di ciascuna di esse.

Frammento testato C#:
```csharp
case "iswaittargetactive": return new InjectionValue(Waiting());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. Waiting

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Zero significa solo che non c'è alcuna risposta in sospeso. Non conferma l'uso riuscito di un'abilità o di un incantesimo sul server.

Frammento testato C#:
```csharp
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Waiting`.

#### 3. GetWaitTargetQueue

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Zero significa solo che non c'è alcuna risposta in sospeso. Non conferma l'uso riuscito di un'abilità o di un incantesimo sul server.

Frammento testato C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetWaitTargetQueue`.

Integer 1 - c'è un bersaglio ritardato non cancellato di un oggetto, tessera o cancellazione della vista successiva; 0 - la coda è vuota. Non ha un cursore aperto; per il cursore utilizzare TargetPresent/Targeting.


## Esempi

### Controllare la preparazione

```vb
# Controllare la preparazione
#
# Controlla se le risposte preparate rimangono nella coda target.
#
# Integer 1 - c'è un bersaglio ritardato non cancellato di un oggetto, tessera o cancellazione della vista successiva; 0
# — la coda è vuota. Non ha un cursore aperto; per l'uso del cursore
# TargetPresent/Targeting.

SUB Main()
    # Dopo WaitTargetSelf e prima del server target è previsto 1.
    # CancelWaitTarget rimuove la coda; il prossimo controllo darà 0.

    UO.WaitTargetSelf()
    UO.Print(STR(UO.IsWaitTargetActive()))
    UO.CancelWaitTarget()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Dopo WaitTargetSelf e prima del server target è previsto 1.
- CancelWaitTarget rimuove la coda; il prossimo controllo darà 0.

### Vincolato ad attendere la risposta da spendere

```vb
# Vincolato ad attendere la risposta da spendere
#
# Controlla se le risposte preparate rimangono nella coda target.
#
# Integer 1 - c'è un bersaglio ritardato non cancellato di un oggetto, tessera o cancellazione della vista successiva; 0
# — la coda è vuota. Non ha un cursore aperto; per l'uso del cursore
# TargetPresent/Targeting.

SUB Main()
    # Il controllo non ha parametri. WAIT=50 ms, aspettative massime 20.
    # Se la risposta rimane, viene annullata. Aggiungi un controllo per il risultato dell'azione del server
    # separatamente.

    VAR attempts = 0
    WHILE UO.IsWaitTargetActive() AND attempts < 20
        WAIT(50)
        attempts = attempts + 1
    WEND
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il controllo non ha parametri. WAIT=50 ms, aspettative massime 20.
- Se la risposta rimane, viene annullata. Aggiungi un controllo separato per il risultato dell'azione del server.

### Mostra la differenza tra uno scoppio e uno spettacolo

```vb
# Mostra la differenza tra uno scoppio e uno spettacolo
#
# Controlla se le risposte preparate rimangono nella coda target.
#
# Integer 1 - c'è un bersaglio ritardato non cancellato di un oggetto, tessera o cancellazione della vista successiva; 0
# — la coda è vuota. Non ha un cursore aperto; per l'uso del cursore
# TargetPresent/Targeting.

SUB Main()
    # La prima riga mostra le risposte differite, la seconda lo stato della vista.
    # Sono possibili una coda senza cursore e un cursore senza coda; questi valori non sono intercambiabili.

    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
    UO.Print('Cursor: ' + STR(UO.TargetPresent()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La prima riga mostra le risposte differite, la seconda lo stato della vista.
- Sono possibili una coda senza cursore e un cursore senza coda; questi valori non sono intercambiabili.

---

[ru](API-UO-IsWaitTargetActive) · [en](API-UO-IsWaitTargetActive-en) · [uk](API-UO-IsWaitTargetActive-uk) · [de](API-UO-IsWaitTargetActive-de) · [fr](API-UO-IsWaitTargetActive-fr) · [it](API-UO-IsWaitTargetActive-it) · [es](API-UO-IsWaitTargetActive-es) · [zh-tw](API-UO-IsWaitTargetActive-zh-tw) · [ja](API-UO-IsWaitTargetActive-ja) · [ko](API-UO-IsWaitTargetActive-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

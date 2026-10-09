# UO.TargetPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Verifica la presenza di un cursore di selezione della destinazione attivo nel client.

## Sintassi esatta

```text
UO.TargetPresent() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer 1 — TargetManager.IsTargeting installato; 0 - non c'è nessun cursore attivo. Viene presa in considerazione anche la vista locale callback. Questo non è serial o lo stato della coda WaitTarget.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Legge lo stato una volta; non attende la visualizzazione del cursore.
- Per attendere il mirino del server dopo un'azione di gioco, utilizza WaitForTarget. Per il risultato locale ClientRequest* - WaitForClientTargetResponse.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Verifica la presenza di un cursore di selezione della destinazione attivo nel client.

Moduli registrati:
```text
UO.TargetPresent() -> Any
```

Legge lo stato una volta; non attende la visualizzazione del cursore.

Frammento testato C#:
```csharp
case "targetpresent": return new InjectionValue(IsTargeting());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. IsTargeting

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per attendere il mirino del server dopo un'azione di gioco, utilizza WaitForTarget. Per il risultato locale ClientRequest* - WaitForClientTargetResponse.

Frammento testato C#:
```csharp
public int IsTargeting() => bridge.IsTargeting();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `IsTargeting`.

#### 3. IsTargeting

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per attendere il mirino del server dopo un'azione di gioco, utilizza WaitForTarget. Per il risultato locale ClientRequest* - WaitForClientTargetResponse.

Frammento testato C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsTargeting`.

Integer 1 — TargetManager.IsTargeting installato; 0 - non c'è nessun cursore attivo. Viene presa in considerazione anche la vista locale callback. Questo non è serial o lo stato della coda WaitTarget.


## Esempi

### Mostra lo stato

```vb
# Mostra lo stato
#
# Verifica la presenza di un cursore di selezione della destinazione attivo nel client.
#
# Integer 1 — TargetManager.IsTargeting installato; 0 - non c'è nessun cursore attivo. Viene anche preso in considerazione
# vista locale callback. Questo non è serial o lo stato della coda WaitTarget.

SUB Main()
    # Non ci sono argomenti.
    # Uscite 1 o 0.

    UO.Print(STR(UO.TargetPresent()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti.
- Uscite 1 o 0.

### Annulla il cursore aperto

```vb
# Annulla il cursore aperto
#
# Verifica la presenza di un cursore di selezione della destinazione attivo nel client.
#
# Integer 1 — TargetManager.IsTargeting installato; 0 - non c'è nessun cursore attivo. Viene anche preso in considerazione
# vista locale callback. Questo non è serial o lo stato della coda WaitTarget.

SUB Main()
    # La condizione è controllata dal cursore attivo.
    # CancelTarget in questo client cancella anche le risposte preparate.

    IF UO.TargetPresent() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La condizione è controllata dal cursore attivo.
- CancelTarget in questo client cancella anche le risposte preparate.

### Dopo aver richiesto un'azione di gioco

```vb
# Dopo aver richiesto un'azione di gioco
#
# Verifica la presenza di un cursore di selezione della destinazione attivo nel client.
#
# Integer 1 — TargetManager.IsTargeting installato; 0 - non c'è nessun cursore attivo. Viene anche preso in considerazione
# vista locale callback. Questo non è serial o lo stato della coda WaitTarget.

SUB Main()
    # UseSkill richiede una competenza, WaitForTarget attende fino a 3000 ms.
    # TargetToObject risponde solo al server attivo target; quando il timeout il ramo non lo fa
    # sta correndo.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        IF UO.TargetPresent() THEN
            UO.TargetToObject('self')
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- UseSkill richiede una competenza, WaitForTarget attende fino a 3000 ms.
- TargetToObject risponde solo al server attivo target; Se c'è un timeout, il ramo non viene eseguito.

---

[ru](API-UO-TargetPresent) · [en](API-UO-TargetPresent-en) · [uk](API-UO-TargetPresent-uk) · [de](API-UO-TargetPresent-de) · [fr](API-UO-TargetPresent-fr) · [it](API-UO-TargetPresent-it) · [es](API-UO-TargetPresent-es) · [zh-tw](API-UO-TargetPresent-zh-tw) · [ja](API-UO-TargetPresent-ja) · [ko](API-UO-TargetPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

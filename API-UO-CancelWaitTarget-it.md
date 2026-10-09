# UO.CancelWaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cancella le risposte del mirino preparate.

## Sintassi esatta

```text
UO.CancelWaitTarget() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

## Comportamento

- Le risposte già inviate al server non vengono richiamate.
- Il cursore aperto rimane attivo; può essere elaborato manualmente in seguito.
- La coda è comune al client: il suo svuotamento vale per le risposte predisposte di tutte le procedure.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Cancella le risposte del mirino preparate. In questa fase vengono chiamati `CancelWaitTarget`. Le risposte già inviate al server non vengono richiamate. Il cursore aperto rimane attivo; può essere elaborato manualmente in seguito. La coda è comune al client: il suo svuotamento vale per le risposte predisposte di tutte le procedure.

```csharp
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. CancelWaitTarget

Il metodo `CancelWaitTarget` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CancelWaitTarget`.

Risultato del comando esterno: Unit - nessun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.


## Esempi

### Rimuovere la preparazione

```vb
# Rimuovere la preparazione
#
# Cancella le risposte del mirino preparate.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come
# true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato
# effettivo Unit.

SUB Main()
    # Non ci sono argomenti.
    # La risposta in sospeso a self viene eliminata.

    # Non ci sono argomenti.
    UO.WaitTargetSelf()
    UO.CancelWaitTarget()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti.
- La risposta in sospeso a self viene eliminata.

### Sostituisci un punto precedentemente preparato

```vb
# Sostituisci un punto precedentemente preparato
#
# Cancella le risposte del mirino preparate.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come
# true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato
# effettivo Unit.

SUB Main()
    # 1445/1690/0 è un esempio di un nuovo punto nel mondo.
    # Le vecchie risposte vengono rimosse prima di impostare un nuovo obiettivo.

    # 1445/1690/0 è un esempio di un nuovo punto nel mondo.
    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1445/1690/0 è un esempio di un nuovo punto nel mondo.
- Le vecchie risposte vengono rimosse prima di impostare un nuovo obiettivo.

### Rifiuta dopo il timeout

```vb
# Rifiuta dopo il timeout
#
# Cancella le risposte del mirino preparate.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come
# true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato
# effettivo Unit.

SUB Main()
    # WAIT=1000 ms è una limitazione di questo esempio.
    # Viene controllata la coda rimanente, non il successo dell'abilità. Se non è presente il mirino
    # del server, il successivo comando esterno non riceverà la vecchia risposta.

    # WAIT=1000 ms è una limitazione di questo esempio.
    UO.WaitTargetSelf()
    UO.UseSkill('Anatomy')
    WAIT(1000)
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- WAIT=1000 ms è una limitazione di questo esempio.
- Viene controllata la coda rimanente, non il successo dell'abilità. Se non è presente il mirino del server, il successivo comando esterno non riceverà la vecchia risposta.

---

[ru](API-UO-CancelWaitTarget) · [en](API-UO-CancelWaitTarget-en) · [uk](API-UO-CancelWaitTarget-uk) · [de](API-UO-CancelWaitTarget-de) · [fr](API-UO-CancelWaitTarget-fr) · [it](API-UO-CancelWaitTarget-it) · [es](API-UO-CancelWaitTarget-es) · [zh-tw](API-UO-CancelWaitTarget-zh-tw) · [ja](API-UO-CancelWaitTarget-ja) · [ko](API-UO-CancelWaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

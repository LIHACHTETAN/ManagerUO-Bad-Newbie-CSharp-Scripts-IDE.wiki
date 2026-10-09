# UO.WaitTargetLast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Prepara una risposta al successivo server di destinazione tramite l'alias lasttarget.

## Sintassi esatta

```text
UO.WaitTargetLast() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

## Comportamento

- La squadra prepara solo una risposta: non utilizza l'oggetto, l'abilità o l'incantesimo stesso. La successiva destinazione del server riceve la destinazione preparata durante l'elaborazione del frame client.
- Le chiamate consecutive formano una coda client comune. Gli oggetti e i target delle coordinate vengono elaborati uno alla volta; le finestre di selezione locale ClientRequest*/Info/contenitore non lo consumano.
- CancelWaitTarget cancella la coda. TerminateAll lo pulisce completamente; l'arresto di una procedura ancora in esecuzione invalida anche le sue risposte in sospeso. Il completamento di una procedura breve normalmente non cancella il target preparato.
- L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WaitTargetLast

Prepara una risposta al successivo server di destinazione tramite l'alias lasttarget.

Moduli registrati:
```text
UO.WaitTargetLast() -> Unit
```

La squadra prepara solo una risposta: non utilizza l'oggetto, l'abilità o l'incantesimo stesso. La successiva destinazione del server riceve la destinazione preparata durante l'elaborazione del frame client.

Frammento testato C#:
```csharp
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetLast`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.


## Esempi

### Preparare l'obiettivo

```vb
# Preparare l'obiettivo
#
# Prepara una risposta al successivo server di destinazione tramite l'alias lasttarget.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # Non ci sono argomenti; Viene utilizzato lasttarget.
    # Il comando non apre la vista ed esegue l'azione stessa.

    UO.WaitTargetLast()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti; Viene utilizzato lasttarget.
- Il comando non apre la vista ed esegue l'azione stessa.

### Verificare la presenza dell'oggetto selezionato

```vb
# Verificare la presenza dell'oggetto selezionato
#
# Prepara una risposta al successivo server di destinazione tramite l'alias lasttarget.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # lasttarget deve risolversi nel personaggio caricato per questa abilità.
    # Il controllo Exists elimina l'oggetto sconosciuto; selezionando il tipo di oggetto e la validità delle abilità
    # rimangono le condizioni dello script.

    IF UO.Exists('lasttarget') THEN
        UO.CancelWaitTarget()
        UO.WaitTargetLast()
        UO.UseSkill('Anatomy')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- lasttarget deve risolversi nel personaggio caricato per questa abilità.
- Il controllo Exists elimina l'oggetto sconosciuto; la scelta del tipo di oggetto e la validità della competenza rimangono condizioni dello script.

### Annulla un target preparato

```vb
# Annulla un target preparato
#
# Prepara una risposta al successivo server di destinazione tramite l'alias lasttarget.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # IsWaitTargetActive controlla la coda di risposta.
    # CancelWaitTarget rimuove la preparazione senza chiudere l'ambito personalizzato già aperto.

    UO.WaitTargetLast()
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- IsWaitTargetActive controlla la coda di risposta.
- CancelWaitTarget rimuove la preparazione senza chiudere l'ambito personalizzato già aperto.

---

[ru](API-UO-WaitTargetLast) · [en](API-UO-WaitTargetLast-en) · [uk](API-UO-WaitTargetLast-uk) · [de](API-UO-WaitTargetLast-de) · [fr](API-UO-WaitTargetLast-fr) · [it](API-UO-WaitTargetLast-it) · [es](API-UO-WaitTargetLast-es) · [zh-tw](API-UO-WaitTargetLast-zh-tw) · [ja](API-UO-WaitTargetLast-ja) · [ko](API-UO-WaitTargetLast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

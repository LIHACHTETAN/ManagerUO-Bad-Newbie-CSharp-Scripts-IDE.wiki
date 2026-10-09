# UO.CancelTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Annulla il cursore attivo e cancella le risposte preparate del mirino.

## Sintassi esatta

```text
UO.CancelTarget() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

## Comportamento

- Le risposte già inviate al server non vengono richiamate.
- L'ambito locale callback viene annullato; Per una destinazione del server attiva, viene inviato un annullamento della destinazione.
- La coda è comune al client: il suo svuotamento vale per le risposte predisposte di tutte le procedure.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. CancelTarget

Annulla il cursore attivo e cancella le risposte preparate del mirino. I rami di errore lanciano NativeSubrutineException: le condizioni sono fornite nel codice. Le risposte già inviate al server non vengono richiamate. La vista locale di callback viene cancellata; Per una destinazione del server attiva, viene inviato un annullamento della destinazione. La coda è comune al client: il suo svuotamento vale per le risposte predisposte di tutte le procedure.

```csharp
else CancelTarget();
                    break;
                case "unsetcatchbag": UnsetReceivingContainer(); break;
                case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
                case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
                case "shutdownwindows":
                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
                default:
                    throw new NativeSubrutineException($"{name}: unknown or unregistered legacy API route.");
            }
            return InjectionValue.Unit;
        }

        private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,
            bool valueStartsWithListName = true)
        {
            string[] fields = (entry ?? string.Empty).Split('|');
            if (expected == null || expected.Count == 0)
                return true;
            int offset = valueStartsWithListName ? 0 : 1;
            if (fields.Length < expected.Count + offset)
                return false;
            for (int index = 0; index < expected.Count; index++)
                if (!fields[index + offset].Equals(expected[index].ToString(),
                        StringComparison.OrdinalIgnoreCase))
                    return false;
            return true;
        }

        public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CancelTarget`.

#### 2. CancelTarget

Il metodo `CancelTarget` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetWaitTargetQueue`, `IsTargeting`, `CancelTarget`.

```csharp
public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
            else
                SystemMessage("Error: no target to cancel");
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CancelTarget`.

#### 3. GetWaitTargetQueue

Il metodo `GetWaitTargetQueue` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetPendingTargetSerials`.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetWaitTargetQueue`.

#### 4. IsTargeting

Il metodo `IsTargeting` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsTargeting`.

#### 5. CancelTarget

Il metodo `CancelTarget` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `ClearPendingTargets`.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CancelTarget`.

Risultato del comando esterno: Unit - nessun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.


## Esempi

### Rimuovere la preparazione

```vb
# Rimuovere la preparazione
#
# Annulla il cursore attivo e cancella le risposte preparate del mirino.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come
# true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato
# effettivo Unit.

SUB Main()
    # Non ci sono argomenti.
    # La risposta in sospeso a self viene eliminata.

    # Non ci sono argomenti.
    UO.WaitTargetSelf()
    UO.CancelTarget()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti.
- La risposta in sospeso a self viene eliminata.

### Sostituisci un punto precedentemente preparato

```vb
# Sostituisci un punto precedentemente preparato
#
# Annulla il cursore attivo e cancella le risposte preparate del mirino.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come
# true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato
# effettivo Unit.

SUB Main()
    # 1445/1690/0 è un esempio di un nuovo punto nel mondo.
    # Le vecchie risposte vengono rimosse prima di impostare un nuovo obiettivo.

    # 1445/1690/0 è un esempio di un nuovo punto nel mondo.
    UO.CancelTarget()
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
# Annulla il cursore attivo e cancella le risposte preparate del mirino.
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
        UO.CancelTarget()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- WAIT=1000 ms è una limitazione di questo esempio.
- Viene controllata la coda rimanente, non il successo dell'abilità. Se non è presente il mirino del server, il successivo comando esterno non riceverà la vecchia risposta.

---

[ru](API-UO-CancelTarget) · [en](API-UO-CancelTarget-en) · [uk](API-UO-CancelTarget-uk) · [de](API-UO-CancelTarget-de) · [fr](API-UO-CancelTarget-fr) · [it](API-UO-CancelTarget-it) · [es](API-UO-CancelTarget-es) · [zh-tw](API-UO-CancelTarget-zh-tw) · [ja](API-UO-CancelTarget-ja) · [ko](API-UO-CancelTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

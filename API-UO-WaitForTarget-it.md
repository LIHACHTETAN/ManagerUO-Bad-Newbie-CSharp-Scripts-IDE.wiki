# UO.WaitForTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Attende la visualizzazione del cursore di destinazione attivo entro il timeout.

## Sintassi esatta

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

## Parametri

- `MaxWaitTimeMS` — Attesa massima in millisecondi. Valori zero e negativi danno un controllo immediato; Non è un'attesa infinita.

## Restituisce

Integer 1 — il cursore era attivo durante la verifica; 0 - timeout senza cursore. Anche il mirino locale callback soddisfa questo test. Questa non è una conferma dell'utilizzo dello WaitTarget preparato: la risposta automatica potrebbe già utilizzare il cursore prima del controllo.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Il controllo viene eseguito con pause fino a 25 ms nel thread dello script e può essere interrotto arrestandolo.
- Il metodo in sé non crea un mirino né seleziona un bersaglio.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Attende la visualizzazione del cursore di destinazione attivo entro il timeout.

Moduli registrati:
```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

Il controllo viene eseguito con pause fino a 25 ms nel thread dello script e può essere interrotto arrestandolo.

Frammento testato C#:
```csharp
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. WaitUntilTargeting

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il metodo in sé non crea un mirino né seleziona un bersaglio.

Frammento testato C#:
```csharp
public int WaitUntilTargeting(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (IsTargeting() != 0) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitUntilTargeting`.

Integer 1 — il cursore era attivo durante la verifica; 0 - timeout senza cursore. Anche il mirino locale callback soddisfa questo test. Questa non è una conferma dell'utilizzo dello WaitTarget preparato: la risposta automatica potrebbe già utilizzare il cursore prima del controllo.


## Esempi

### Aspettatevi una vista abilità

```vb
# Aspettatevi una vista abilità
#
# Attende la visualizzazione del cursore di destinazione attivo entro il timeout.
#
# Integer 1 — il cursore era attivo durante il test; 0 - timeout senza cursore. Locale
# Anche il mirino callback soddisfa questo test. Questa non è una prova di utilizzo
# preparato da WaitTarget: la risposta automatica potrebbe già occupare il cursore prima del controllo.

SUB Main()
    # MaxWaitTimeMS=3000, quindi viene selezionato self.
    # WaitTargetSelf non è preimpostato: questo esempio risponde esplicitamente.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- MaxWaitTimeMS=3000, quindi viene selezionato self.
- WaitTargetSelf non è preimpostato: questo esempio risponde esplicitamente.

### Un assegno

```vb
# Un assegno
#
# Attende la visualizzazione del cursore di destinazione attivo entro il timeout.
#
# Integer 1 — il cursore era attivo durante il test; 0 - timeout senza cursore. Locale
# Anche il mirino callback soddisfa questo test. Questa non è una prova di utilizzo
# preparato da WaitTarget: la risposta automatica potrebbe già occupare il cursore prima del controllo.

SUB Main()
    # MaxWaitTimeMS=0.
    # ready - 1 o 0; Non c'è una lunga pausa.

    VAR ready = UO.WaitForTarget(0)
    UO.Print(STR(ready))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- MaxWaitTimeMS=0.
- ready - 1 o 0; Non c'è una lunga pausa.

### Gestire il timeout

```vb
# Gestire il timeout
#
# Attende la visualizzazione del cursore di destinazione attivo entro il timeout.
#
# Integer 1 — il cursore era attivo durante il test; 0 - timeout senza cursore. Locale
# Anche il mirino callback soddisfa questo test. Questa non è una prova di utilizzo
# preparato da WaitTarget: la risposta automatica potrebbe già occupare il cursore prima del controllo.

SUB Main()
    # 500 - mezzo secondo.
    # L'assenza di vista può significare un fallimento dell'azione o la sua elaborazione automatica: controllo
    # rivista di giochi.

    IF UO.WaitForTarget(500) = 0 THEN
        UO.CancelWaitTarget()
        UO.Print('Cursor did not arrive')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 500 - mezzo secondo.
- L'assenza di visuale può significare che l'azione è fallita o viene elaborata automaticamente: controlla il registro di gioco.

---

[ru](API-UO-WaitForTarget) · [en](API-UO-WaitForTarget-en) · [uk](API-UO-WaitForTarget-uk) · [de](API-UO-WaitForTarget-de) · [fr](API-UO-WaitForTarget-fr) · [it](API-UO-WaitForTarget-it) · [es](API-UO-WaitForTarget-es) · [zh-tw](API-UO-WaitForTarget-zh-tw) · [ja](API-UO-WaitForTarget-ja) · [ko](API-UO-WaitForTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.WaitGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Registra una sequenza ordinata di risposte singole ai pulsanti. Lo script prosegue subito; una finestra assente non lo blocca per 30 secondi.

## Sintassi esatta

```text
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
```

## Parametri

- `triggerId` — Integer ButtonID o String numerica. Una stringa può contenere una sequenza separata da | o virgole. Le forme con 2..16 argomenti accettano anche array e sequenze annidate. Gli ID vengono analizzati prima della registrazione. Sequenza vuota, oltre 256 pulsanti in attesa nel client o oltre 32 livelli generano un errore senza registrazione parziale.
- `Value` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger1` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger2` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger3` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger4` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger5` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger6` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger7` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger8` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger9` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger10` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger11` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger12` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger13` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger14` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger15` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.
- `trigger16` — Elemento della sequenza: Integer ButtonID, String numerica, stringa separata da |/virgole o Array di tali elementi. Da sinistra a destra secondo limiti e regole di triggerId. Value è il nome del singolo parametro Any, che accetta anche un array.

## Restituisce

Unit — nessun valore restituito: né successo, né nuovo valore, né conferma del server.

## Comportamento

- Serve un vero pulsante Activate con il ButtonID richiesto; cambi di pagina e finestre non corrispondenti vengono ignorati. Gli ID successivi non superano il primo in attesa. Al massimo una risposta per finestra a ogni ricezione della disposizione. Una disposizione ricostruita può riutilizzare lo stesso oggetto finestra.
- Un altro WaitGump dello stesso script aggiunge alla sua sequenza in attesa. Nessun filtro GumpID: usare NumGumpButton o SendGumpSelect per la selezione precisa. ButtonID=0 richiede un pulsante Activate reale con ID 0; non è una chiusura universale.
- La conclusione normale della procedura conserva le azioni. L’annullamento del proprietario o Terminate con il suo nome le rimuove; TerminateAll le rimuove tutte, anche quelle di procedure concluse. Cambiare mondo svuota la coda. Nessun salvataggio nel profilo.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WaitGump

Registra una sequenza di risposte singole ai pulsanti. L'esecuzione dello script continua immediatamente; l'assenza di una finestra non provoca un ritardo di 30 secondi.

Moduli registrati:
```text
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```

Cerca un vero pulsante Activate con lo ButtonID desiderato; I pulsanti per cambiare pagina e finestra senza il pulsante richiesto vengono saltati. I successivi ID non bypassano il primo in attesa. Per una consegna di markup: non più di una risposta in una finestra. Il markup aggiornato può utilizzare lo stesso oggetto finestra.

Frammento testato C#:
```csharp
public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                    .Select(value => new InjectionValue(value.Trim())).ToArray();
                CompactWaitGump(chain);
                return;
            }
            WaitGump(NumberConversions.ToInt(triggerId));
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitGump`.

#### 2. WaitGump

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il successivo WaitGump dello stesso script completa la sequenza in sospeso. La ricerca non è limitata a GumpID: per una selezione precisa utilizzare NumGumpButton o SendGumpSelect. ButtonID=0 funzionerà solo con un pulsante esistente Activate con ID 0; Questa non è una chiusura universale.

Frammento testato C#:
```csharp
public void WaitGump(int triggerId)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });
            else bridge.WaitGumpSelect(triggerId, 30_000);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitGump`.

#### 3. ExecuteClientApiCompatibility

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il normale completamento della procedura risparmia l'attesa. Cancellare il proprietario o Terminate con il suo nome rimuove le sue aspettative; TerminateAll cancella tutto, compresi quelli rimanenti dopo il completamento delle procedure. Cambiare il mondo cancella la coda. Le aspettative non vengono salvate nel profilo.

Frammento testato C#:
```csharp
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 4. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il normale completamento della procedura risparmia l'attesa. Cancellare il proprietario o Terminate con il suo nome rimuove le sue aspettative; TerminateAll cancella tutto, compresi quelli rimanenti dopo il completamento delle procedure. Cambiare il mondo cancella la coda. Le aspettative non vengono salvate nel profilo.

Frammento testato C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 5. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il normale completamento della procedura risparmia l'attesa. Cancellare il proprietario o Terminate con il suo nome rimuove le sue aspettative; TerminateAll cancella tutto, compresi quelli rimanenti dopo il completamento delle procedure. Cambiare il mondo cancella la coda. Le aspettative non vengono salvate nel profilo.

Frammento testato C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
                int capturedArity = arity;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 6. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il normale completamento della procedura risparmia l'attesa. Cancellare il proprietario o Terminate con il suo nome rimuove le sue aspettative; TerminateAll cancella tutto, compresi quelli rimanenti dopo il completamento delle procedure. Cambiare il mondo cancella la coda. Le aspettative non vengono salvate nel profilo.

Frammento testato C#:
```csharp
                string[] names = Enumerable.Range(1, capturedArity).Select(i => $"trigger{i}").ToArray();
                metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", capturedArity,
                    values =>
                    {
                        CompactWaitGump(values);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 7. CompactWaitGump

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il normale completamento della procedura risparmia l'attesa. Cancellare il proprietario o Terminate con il suo nome rimuove le sue aspettative; TerminateAll cancella tutto, compresi quelli rimanenti dopo il completamento delle procedure. Cambiare il mondo cancella la coda. Le aspettative non vengono salvate nel profilo.

Frammento testato C#:
```csharp
private int CompactWaitGump(InjectionValue[] values)
        {
            if (values == null || values.Length == 0)
                throw new NativeSubrutineException("UO.WaitGump requires at least one trigger/button id.");

            if (bridge is IApiGumpAutomation automation)
            {
                var buttons = new List<int>();
                CollectGumpButtons(values, buttons);
                automation.QueueGumpButtons(buttons.ToArray());
                return 1;
            }

            foreach (InjectionValue value in values)
            {
                if (value.Kind == InjectionValueKind.Array)
                {
                    if (CompactWaitGump(value.Array) == 0)
                        return 0;
                    continue;
                }

                if (value.Kind == InjectionValueKind.String
                    && ((value.String ?? string.Empty).Contains('|') || (value.String ?? string.Empty).Contains(',')))
                {
                    InjectionValue[] nested = (value.String ?? string.Empty)
                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                        .Select(part => new InjectionValue(part.Trim())).ToArray();
                    if (CompactWaitGump(nested) == 0)
                        return 0;
                    continue;
                }

                int triggerId = NumberConversions.ToInt(value);
                if (bridge.WaitGumpSelect(triggerId, 30_000) == 0)
                    return 0;
            }
            return 1;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CompactWaitGump`.

#### 8. WaitGumpSelect

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il normale completamento della procedura risparmia l'attesa. Cancellare il proprietario o Terminate con il suo nome rimuove le sue aspettative; TerminateAll cancella tutto, compresi quelli rimanenti dopo il completamento delle procedure. Cambiare il mondo cancella la coda. Le aspettative non vengono salvate nel profilo.

Frammento testato C#:
```csharp
public int WaitGumpSelect(int triggerId, int timeoutMs)
        {
            HashSet<Gump> existing = Invoke(() => ServerGumpsUnsafe().ToHashSet());
            DateTime timeout = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty));
                if (sent != 0)
                    return 1;
                if (DateTime.UtcNow >= timeout)
                    break;
                Wait(50);
            }
            while (true);
            Error($"UO.WaitGump: timeout waiting to select button {triggerId}");
            return 0;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitGumpSelect`.

Unit - non restituisce nulla: né successo, né un nuovo valore, né conferma del server.


## Esempi

### Una risposta

```vb
# Una risposta
#
# Registra una sequenza ordinata di risposte singole ai pulsanti. Lo script prosegue subito; una
# finestra assente non lo blocca per 30 secondi.
#
# Unit — nessun valore restituito: né successo, né nuovo valore, né conferma del server.

SUB Main()
    # 100 è il ButtonID della risposta. WaitGump lo registra prima di UseObject; la prosecuzione
    # dello script non prova la conferma del server.

    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 100 è il ButtonID della risposta. WaitGump lo registra prima di UseObject; la prosecuzione dello script non prova la conferma del server.

### Più passaggi

```vb
# Più passaggi
#
# Registra una sequenza ordinata di risposte singole ai pulsanti. Lo script prosegue subito; una
# finestra assente non lo blocca per 30 secondi.
#
# Unit — nessun valore restituito: né successo, né nuovo valore, né conferma del server.

SUB Main()
    # 7, 22 e 1 sono ButtonID di moduli successivi, controllati in questo ordine. Il numero di
    # argomenti non è un ritardo; viene registrata l’intera sequenza.

    UO.WaitGump(7,22,1)
    UO.UseObject('0x40001234')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 7, 22 e 1 sono ButtonID di moduli successivi, controllati in questo ordine. Il numero di argomenti non è un ritardo; viene registrata l’intera sequenza.

### Annullare le attese

```vb
# Annullare le attese
#
# Registra una sequenza ordinata di risposte singole ai pulsanti. Lo script prosegue subito; una
# finestra assente non lo blocca per 30 secondi.
#
# Unit — nessun valore restituito: né successo, né nuovo valore, né conferma del server.

SUB Main()
    # La stringa 7|22|1 descrive la stessa sequenza. TerminateAll elimina tutte le azioni gump in
    # attesa e arresta tutte le procedure; l’effetto è globale.

    UO.WaitGump('7|22|1')
    UO.TerminateAll()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La stringa 7|22|1 descrive la stessa sequenza. TerminateAll elimina tutte le azioni gump in attesa e arresta tutte le procedure; l’effetto è globale.

---

[ru](API-UO-WaitGump) · [en](API-UO-WaitGump-en) · [uk](API-UO-WaitGump-uk) · [de](API-UO-WaitGump-de) · [fr](API-UO-WaitGump-fr) · [it](API-UO-WaitGump-it) · [es](API-UO-WaitGump-es) · [zh-tw](API-UO-WaitGump-zh-tw) · [ja](API-UO-WaitGump-ja) · [ko](API-UO-WaitGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

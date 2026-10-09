# UO.WaitTargetObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Prepara una o due risposte serial consecutive alle visualizzazioni del server.

## Sintassi esatta

```text
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
UO.WaitTargetObject(id:String) -> Unit
```

## Parametri

- `id` — Serial/ID di un elemento o carattere, un numero o hex/stringa decimale, self/backpack/lasttarget/lastobject o il nome salvato AddObject. Questo non è type. Prima di agire su un oggetto con nome, controllare Exists; un alias non risolto dà serial 0. Un singolo argomento specifica un obiettivo. I formati numerico e stringa aggiornano TicksTarget allo stesso modo.
- `ObjID` — Serial/ID di un elemento o carattere, un numero o hex/stringa decimale, self/backpack/lasttarget/lastobject o il nome salvato AddObject. Questo non è type. Prima di agire su un oggetto con nome, controllare Exists; un alias non risolto dà serial 0. Un singolo argomento specifica un obiettivo. I formati numerico e stringa aggiornano TicksTarget allo stesso modo.
- `id1` — Serial/ID di un elemento o carattere, un numero o hex/stringa decimale, self/backpack/lasttarget/lastobject o il nome salvato AddObject. Questo non è type. Prima di agire su un oggetto con nome, controllare Exists; un alias non risolto dà serial 0. Il primo obiettivo del modulo è con due righe.
- `id2` — Serial/ID di un elemento o carattere, un numero o hex/stringa decimale, self/backpack/lasttarget/lastobject o il nome salvato AddObject. Questo non è type. Prima di agire su un oggetto con nome, controllare Exists; un alias non risolto dà serial 0. Il secondo scopo del modulo è con due righe; si applica al successivo ambito individuale.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

## Comportamento

- La squadra prepara solo una risposta: non utilizza l'oggetto, l'abilità o l'incantesimo stesso. La successiva destinazione del server riceve la destinazione preparata durante l'elaborazione del frame client.
- Le chiamate consecutive formano una coda client comune. Gli oggetti e i target delle coordinate vengono elaborati uno alla volta; le finestre di selezione locale ClientRequest*/Info/contenitore non lo consumano.
- CancelWaitTarget cancella la coda. TerminateAll lo pulisce completamente; l'arresto di una procedura ancora in esecuzione invalida anche le sue risposte in sospeso. Il completamento di una procedura breve normalmente non cancella il target preparato.
- L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WaitTargetObject

Prepara una o due risposte serial consecutive alle visualizzazioni del server.

Moduli registrati:
```text
UO.WaitTargetObject(id:String) -> Unit
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
```

La squadra prepara solo una risposta: non utilizza l'oggetto, l'abilità o l'incantesimo stesso. La successiva destinazione del server riceve la destinazione preparata durante l'elaborazione del frame client.

Frammento testato C#:
```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetObject`.

#### 2. WaitTargetObject

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Le chiamate consecutive formano una coda client comune. Gli oggetti e i target delle coordinate vengono elaborati uno alla volta; le finestre di selezione locale ClientRequest*/Info/contenitore non lo consumano.

Frammento testato C#:
```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetObject`.

#### 3. WaitTargetObject

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

CancelWaitTarget cancella la coda. TerminateAll lo pulisce completamente; l'arresto di una procedura ancora in esecuzione invalida anche le sue risposte in sospeso. Il completamento di una procedura breve normalmente non cancella il target preparato.

Frammento testato C#:
```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetObject`.

#### 4. WaitTargetObject

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

Frammento testato C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetObject`.

#### 5. ExecuteClientApiCompatibility

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

Frammento testato C#:
```csharp
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 6. WaitTargetObject

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

Frammento testato C#:
```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetObject`.

#### 7. WaitTargetObject

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

Frammento testato C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetObject`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.


## Esempi

### Preseleziona te stesso per un'abilità

```vb
# Preseleziona te stesso per un'abilità
#
# Prepara una o due risposte serial consecutive alle visualizzazioni del server.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # id="self" - serial del tuo personaggio. CancelWaitTarget rimuove le risposte preparate in precedenza.
    # UseSkill richiede un'abilità; la vista del suo server riceve un bersaglio preparato.

    UO.CancelWaitTarget()
    UO.WaitTargetObject('self')
    UO.UseSkill('Anatomy')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- id="self" - serial del tuo personaggio. CancelWaitTarget rimuove le risposte preparate in precedenza.
- UseSkill richiede un'abilità; la vista del suo server riceve un bersaglio preparato.

### Seleziona un oggetto conosciuto tramite il numero serial

```vb
# Seleziona un oggetto conosciuto tramite il numero serial
#
# Prepara una o due risposte serial consecutive alle visualizzazioni del server.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # objectId - esempio serial: sostituisci con il tuo. Questo non è graphic/type.
    # Qui l'obiettivo è appena stato preparato. Il passaggio successivo dello script dovrebbe chiamare un'azione così
    # mi aspetto davvero target.

    VAR objectId = 0x40001234
    IF UO.Exists(objectId) THEN
        UO.WaitTargetObject(objectId)
        UO.Print('Object target prepared')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- objectId - esempio serial: sostituisci con il tuo. Questo non è graphic/type.
- Qui l'obiettivo è appena stato preparato. Il passaggio successivo nello script dovrebbe richiamare l'azione che effettivamente prevede target.

### Due mirini: primo oggetto e secondo oggetto

```vb
# Due mirini: primo oggetto e secondo oggetto
#
# Prepara una o due risposte serial consecutive alle visualizzazioni del server.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # source e destination sono nomi predefiniti di AddObject. GetSerial restituisce le righe
    # adatto per forma id1/id2.
    # Il primo server utilizza first, il secondo second. Adatto solo per l'azione a due
    # mirini sequenziali; Elimina un secondo bersaglio non necessario prima di intraprendere un'altra azione.

    VAR first = UO.GetSerial('source')
    VAR second = UO.GetSerial('destination')
    IF UO.Exists(first) AND UO.Exists(second) THEN
        UO.CancelWaitTarget()
        UO.WaitTargetObject(first, second)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- source e destination sono nomi predefiniti di AddObject. GetSerial restituisce righe adatte al formato id1/id2.
- Il primo server utilizza first, il secondo second. Adatto solo per azioni con due mirini sequenziali; Elimina un secondo bersaglio non necessario prima di intraprendere un'altra azione.

---

[ru](API-UO-WaitTargetObject) · [en](API-UO-WaitTargetObject-en) · [uk](API-UO-WaitTargetObject-uk) · [de](API-UO-WaitTargetObject-de) · [fr](API-UO-WaitTargetObject-fr) · [it](API-UO-WaitTargetObject-it) · [es](API-UO-WaitTargetObject-es) · [zh-tw](API-UO-WaitTargetObject-zh-tw) · [ja](API-UO-WaitTargetObject-ja) · [ko](API-UO-WaitTargetObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

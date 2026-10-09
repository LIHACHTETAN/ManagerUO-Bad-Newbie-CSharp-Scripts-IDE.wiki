# UO.WaitTargetXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Prepara un bersaglio con coordinate graphic=0 per la prossima vista del server.

## Sintassi esatta

```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

## Parametri

- `X` — Coordinata mondiale X sulla mappa corrente, 0..65535. Questo non è un pixel dello schermo o una coordinata Gump.
- `x` — Coordinata mondiale X sulla mappa corrente, 0..65535. Questo non è un pixel dello schermo o una coordinata Gump.
- `Y` — Coordinata mondiale Y sulla mappa corrente, 0..65535.
- `y` — Coordinata mondiale Y sulla mappa corrente, 0..65535.
- `Z` — L'altezza del punto di gioco, per la rete target utilizzare -128..127. Questo non è un pavimento o uno strato di attrezzature.
- `z` — L'altezza del punto di gioco, per la rete target utilizzare -128..127. Questo non è un pavimento o uno strato di attrezzature.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

## Comportamento

- La squadra prepara solo una risposta: non utilizza l'oggetto, l'abilità o l'incantesimo stesso. La successiva destinazione del server riceve la destinazione preparata durante l'elaborazione del frame client.
- Le chiamate consecutive formano una coda client comune. Gli oggetti e i target delle coordinate vengono elaborati uno alla volta; le finestre di selezione locale ClientRequest*/Info/contenitore non lo consumano.
- CancelWaitTarget cancella la coda. TerminateAll lo pulisce completamente; l'arresto di una procedura ancora in esecuzione invalida anche le sue risposte in sospeso. Il completamento di una procedura breve normalmente non cancella il target preparato.
- L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Prepara un bersaglio con coordinate graphic=0 per la prossima vista del server.

Moduli registrati:
```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

La squadra prepara solo una risposta: non utilizza l'oggetto, l'abilità o l'incantesimo stesso. La successiva destinazione del server riceve la destinazione preparata durante l'elaborazione del frame client.

Frammento testato C#:
```csharp
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. WaitTargetTile

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Le chiamate consecutive formano una coda client comune. Gli oggetti e i target delle coordinate vengono elaborati uno alla volta; le finestre di selezione locale ClientRequest*/Info/contenitore non lo consumano.

Frammento testato C#:
```csharp
public void WaitTargetTile(InjectionValue selector)
        {
            string name = selector.Kind == InjectionValueKind.String
                ? (selector.String ?? string.Empty).Trim()
                : string.Empty;
            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");

            int[] tile = bridge.LastTile() ?? Array.Empty<int>();
            if (tile.Length < 4)
            {
                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");
                bridge.CancelNextTarget();
                return;
            }
            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);
            ticksTarget = Timer();
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetTile`.

#### 3. WaitTargetTile

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

CancelWaitTarget cancella la coda. TerminateAll lo pulisce completamente; l'arresto di una procedura ancora in esecuzione invalida anche le sue risposte in sospeso. Il completamento di una procedura breve normalmente non cancella il target preparato.

Frammento testato C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetTile`.

#### 4. WaitTargetTile

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

Frammento testato C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetTile`.

#### 5. LastTile

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

Frammento testato C#:
```csharp
public int[] LastTile() => Invoke(() =>
        {
            LastTargetInfo info = _world.TargetManager.LastTargetInfo;
            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `LastTile`.

#### 6. CancelNextTarget

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

Frammento testato C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CancelNextTarget`.

#### 7. WaitTargetTile

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

Frammento testato C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetTile`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.


## Esempi

### Specificare un punto nel mondo

```vb
# Specificare un punto nel mondo
#
# Prepara un bersaglio con coordinate graphic=0 per la prossima vista del server.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # X=1445, Y=1690, Z=0. Graphic è uguale a 0.
    # La risposta verrà inviata quando verrà visualizzata la vista delle coordinate del server.

    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- X=1445, Y=1690, Z=0. Graphic è uguale a 0.
- La risposta verrà inviata quando verrà visualizzata la vista delle coordinate del server.

### Usa il punto sotto il carattere

```vb
# Usa il punto sotto il carattere
#
# Prepara un bersaglio con coordinate graphic=0 per la prossima vista del server.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # X/Y/Z vengono letti dal tuo personaggio.
    # Questo è un bersaglio con coordinate, non object target sullo serial del personaggio. Per quest'ultimo è necessario
    # WaitTargetSelf.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.WaitTargetXYZ(x, y, z)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- X/Y/Z vengono letti dal tuo personaggio.
- Questo è un bersaglio con coordinate, non object target sullo serial del personaggio. Per quest'ultimo è necessario WaitTargetSelf.

### Preparare un punto per lo strumento

```vb
# Preparare un punto per lo strumento
#
# Prepara un bersaglio con coordinate graphic=0 per la prossima vista del server.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # Sostituisci le coordinate con il punto di estrazione. UseType cerca nello zaino una pala type=0x0F39 di qualsiasi colore.
    # Se non è disponibile uno strumento adatto, rimuovere prima la preparazione tramite CancelWaitTarget
    # passare ad un'altra azione.

    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
    UO.UseType(0x0F39, -1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sostituisci le coordinate con il punto di estrazione. UseType cerca nello zaino una pala type=0x0F39 di qualsiasi colore.
- Se non è disponibile uno strumento adatto, rimuovere la preparazione tramite CancelWaitTarget prima di passare ad un'altra azione.

---

[ru](API-UO-WaitTargetXYZ) · [en](API-UO-WaitTargetXYZ-en) · [uk](API-UO-WaitTargetXYZ-uk) · [de](API-UO-WaitTargetXYZ-de) · [fr](API-UO-WaitTargetXYZ-fr) · [it](API-UO-WaitTargetXYZ-it) · [es](API-UO-WaitTargetXYZ-es) · [zh-tw](API-UO-WaitTargetXYZ-zh-tw) · [ja](API-UO-WaitTargetXYZ-ja) · [ko](API-UO-WaitTargetXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

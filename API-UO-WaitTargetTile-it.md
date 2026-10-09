# UO.WaitTargetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Prepara un target di coordinate con grafica a riquadri opzionale.

## Sintassi esatta

```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
```

## Parametri

- `selector` — Solo nella forma con un argomento: la stringa "lasttile", che ripete il punto salvato.
- `type` — Piastrella Graphic/type, 0..65535, non serial. Zero indica un target di coordinate senza grafica specificata. Presente in forma di quattro argomenti; nella forma x/y/z è uguale a 0.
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

#### 1. WaitTargetTile

Prepara un target di coordinate con grafica a riquadri opzionale.

Moduli registrati:
```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
```

La squadra prepara solo una risposta: non utilizza l'oggetto, l'abilità o l'incantesimo stesso. La successiva destinazione del server riceve la destinazione preparata durante l'elaborazione del frame client.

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

#### 2. WaitTargetTile

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Le chiamate consecutive formano una coda client comune. Gli oggetti e i target delle coordinate vengono elaborati uno alla volta; le finestre di selezione locale ClientRequest*/Info/contenitore non lo consumano.

Frammento testato C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetTile`.

#### 3. WaitTargetTile

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

CancelWaitTarget cancella la coda. TerminateAll lo pulisce completamente; l'arresto di una procedura ancora in esecuzione invalida anche le sue risposte in sospeso. Il completamento di una procedura breve normalmente non cancella il target preparato.

Frammento testato C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetTile`.

#### 4. LastTile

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

#### 5. CancelNextTarget

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

Frammento testato C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CancelNextTarget`.

#### 6. WaitTargetTile

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

Frammento testato C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetTile`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.


## Esempi

### Coordinate senza graphic

```vb
# Coordinate senza graphic
#
# Prepara un target di coordinate con grafica a riquadri opzionale.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # x=1445, y=1690, z=0; lo type mancante è uguale a 0.
    # Questo è il punto del mondo. Il comando non sposta il personaggio né posiziona l'oggetto nel gump.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(1445, 1690, 0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- x=1445, y=1690, z=0; lo type mancante è uguale a 0.
- Questo è il punto del mondo. Il comando non sposta il personaggio né posiziona l'oggetto nel gump.

### Indicare esplicitamente la tessera graphic

```vb
# Indicare esplicitamente la tessera graphic
#
# Prepara un target di coordinate con grafica a riquadri opzionale.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # type=0x0CCA - grafica di esempio; usa il vero type della tessera selezionata. x/y/z: il suo mondo
    # posizione.
    # Graphic e le coordinate devono descrivere l'oggetto della mappa desiderato; il server verifica la validità del target.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- type=0x0CCA - grafica di esempio; usa il vero type della tessera selezionata. x/y/z è la sua posizione mondiale.
- Graphic e le coordinate devono descrivere l'oggetto della mappa desiderato; il server verifica la validità del target.

### Ripete il punto salvato dell'ultimo target

```vb
# Ripete il punto salvato dell'ultimo target
#
# Prepara un target di coordinate con grafica a riquadri opzionale.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # selector consente solo alla stringa lasttile di non fare distinzione tra maiuscole e minuscole. Un'altra stringa o numero in
    # il modulo con argomento singolo causa un errore.
    # Vengono utilizzati gli ultimi campi del riquadro in TargetManager. Prima della prima scelta possono essere nulli:
    # Per prima cosa seleziona il punto desiderato nel gioco. Tre o quattro argomenti consentono di impostarlo in modo esplicito.

    UO.WaitTargetTile('lasttile')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- selector consente solo alla stringa lasttile di non fare distinzione tra maiuscole e minuscole. Un'altra stringa o numero nella forma di un argomento causa un errore.
- Vengono utilizzati gli ultimi campi del riquadro in TargetManager. Prima della prima scelta, possono essere zero: seleziona prima il punto desiderato nel gioco. Tre o quattro argomenti consentono di impostarlo in modo esplicito.

---

[ru](API-UO-WaitTargetTile) · [en](API-UO-WaitTargetTile-en) · [uk](API-UO-WaitTargetTile-uk) · [de](API-UO-WaitTargetTile-de) · [fr](API-UO-WaitTargetTile-fr) · [it](API-UO-WaitTargetTile-it) · [es](API-UO-WaitTargetTile-es) · [zh-tw](API-UO-WaitTargetTile-zh-tw) · [ja](API-UO-WaitTargetTile-ja) · [ko](API-UO-WaitTargetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

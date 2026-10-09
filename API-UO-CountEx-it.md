# UO.CountEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Esegue una ricerca e riassume le unità degli elementi trovati.

## Sintassi esatta

```text
UO.CountEx(ObjType:Any, Color:Any, Container:Any) -> Integer
```

## Parametri

- `type` — Graphic/type di un articolo (ad esempio 0x0EED), non serial. -1 o 0xFFFF - qualsiasi type.
- `ObjType` — Graphic/type di un articolo (ad esempio 0x0EED), non serial. -1 o 0xFFFF - qualsiasi type.
- `color` — Articolo Hue; -1 o 0xFFFF: qualsiasi colore. In Count(type) e CountGround(type) il valore predefinito è -1.
- `Color` — Articolo Hue; -1 o 0xFFFF: qualsiasi colore. In Count(type) e CountGround(type) il valore predefinito è -1.
- `container` — In Count(type,color,container): my o -1 numerico - tutti gli articoli il cui proprietario principale è self (inclusi equipaggiamento e borse annidate); backpack/serial — il contenuto del contenitore specificato è ricorsivo; UO.Ground(), 0/"0", ground o 1 espliciti - oggetti e Mobile a terra. In CountEx, i numerici -1 e 0xFFFFFFFF indicano anche il terreno e lo specifico serial indica solo il contenuto diretto. CountEx accetta backpack e nomina AddObject; il nome sconosciuto causa un errore di script. Controllare lo serial ricevuto prima di chiamare: un null esplicito seleziona il terreno, non il contenitore mancante.
- `Container` — In Count(type,color,container): my o -1 numerico - tutti gli articoli il cui proprietario principale è self (inclusi equipaggiamento e borse annidate); backpack/serial — il contenuto del contenitore specificato è ricorsivo; UO.Ground(), 0/"0", ground o 1 espliciti - oggetti e Mobile a terra. In CountEx, i numerici -1 e 0xFFFFFFFF indicano anche il terreno e lo specifico serial indica solo il contenuto diretto. CountEx accetta backpack e nomina AddObject; il nome sconosciuto causa un errore di script. Controllare lo serial ricevuto prima di chiamare: un null esplicito seleziona il terreno, non il contenitore mancante.

## Restituisce

Integer - la somma di max(1, Amount) degli oggetti trovati; ogni Mobile aggiunge 1. 0 nessuna corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount, FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.

## Comportamento

- Count, con uno o due argomenti, cerca gli oggetti di proprietà di self, inclusi equipaggiamento e borse annidate. CountGround cerca sempre i terreni, incluso Mobile corrispondente, ma escluso self.
- Count(type,color,serial) bypassa i sacchetti nidificati, CountEx(type,color,serial) - solo contenuti diretti. Le restrizioni FindDistance/FindVertical si applicano ai terreni; Ignore viene applicato agli oggetti trovati.
- Il risultato dipende dal contenuto dei contenitori già ricevuti. Non è prevista l'apertura automatica o la richiesta del server per un inventario completo.
- In questo caso Basic CountEx sostituisce il risultato complessivo della ricerca allo stesso modo di Count. Questo è diverso dalla guida di Stealth CountEx in cui vengono ripristinati i campi di ricerca. Salva UO.GetFoundItems() prima del conteggio se il vecchio array ID è ancora necessario.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Esegue una ricerca e riassume le unità degli elementi trovati. In questa fase vengono chiamati `FindType`, `FindFullQuantity`. Count, con uno o due argomenti, cerca gli oggetti di proprietà di self, inclusi equipaggiamento e borse annidate. CountGround cerca sempre i terreni, incluso Mobile corrispondente, ma escluso self. Count(type,color,serial) bypassa i sacchetti nidificati, CountEx(type,color,serial) - solo contenuti diretti. I limiti FindDistance/FindVertical si applicano al terreno; Ignore si applica agli oggetti trovati. Il risultato dipende dal contenuto dei contenitori già ricevuti. Non è prevista l'apertura automatica o la richiesta del server per un inventario completo. In questo Basic, CountEx sostituisce il risultato complessivo della ricerca allo stesso modo di Count. Questo è diverso dalla guida di Stealth CountEx in cui vengono ripristinati i campi di ricerca. Salva UO.GetFoundItems() prima del conteggio se il vecchio array ID è ancora necessario.

```csharp
case "countex":
                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);
                    return new InjectionValue(bridge.FindFullQuantity());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ResolveType

Il metodo `ResolveType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ResolveType`.

#### 3. ResolveType

Il metodo `ResolveType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `Types` viene letto o modificato.

```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ResolveType`.

#### 4. ResolveType

Il metodo `ResolveType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `IsTargeting`, `GetWaitTargetQueue`, `CancelTarget`.

```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ResolveType`.

#### 5. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `IgnoreTypeLists`, `SelectedIgnoreList` viene letto o modificato.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `FindType`.

#### 6. FindFullQuantity

Il metodo `FindFullQuantity` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `FindFullQuantity`.

#### 7. IsTargeting

Il metodo `IsTargeting` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsTargeting`.

#### 8. GetWaitTargetQueue

Il metodo `GetWaitTargetQueue` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetPendingTargetSerials`.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetWaitTargetQueue`.

#### 9. CancelTarget

Il metodo `CancelTarget` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `ClearPendingTargets`.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CancelTarget`.

Risultato del comando esterno: Integer - la somma di max(1, Amount) degli elementi trovati; ogni Mobile aggiunge 1. 0 nessuna corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount, FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.


## Esempi

### Contare le unità d'oro

```vb
# Contare le unità d'oro
#
# Esegue una ricerca e riassume le unità degli elementi trovati.
#
# Integer - la somma di max(1, Amount) degli oggetti trovati; ogni Mobile aggiunge 1. 0 nessuna
# corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount,
# FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.

SUB Main()
    # type=0x0EED, color=-1. Area - zaino; prendere in considerazione la differenza di ricorsività
    # Count/CountEx.
    # Una pila di 1000 darà units=1000, non 1.

    # type=0x0EED, color=-1. Area - zaino; prendere in considerazione la differenza di ricorsività Count/CountEx.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    UO.Print('Units: ' + STR(units))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- type=0x0EED, color=-1. Area - zaino; prendere in considerazione la differenza di ricorsività Count/CountEx.
- Una pila di 1000 darà units=1000, non 1.

### Mostra unità e numero di oggetti separatamente

```vb
# Mostra unità e numero di oggetti separatamente
#
# Esegue una ricerca e riassume le unità degli elementi trovati.
#
# Integer - la somma di max(1, Amount) degli oggetti trovati; ogni Mobile aggiunge 1. 0 nessuna
# corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount,
# FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.

SUB Main()
    # FindCount viene letto immediatamente dopo Count, prima di un'altra ricerca.
    # Due pile di 50 producono 2 items e 100 units.

    # FindCount viene letto immediatamente dopo Count, prima di un'altra ricerca.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FindCount viene letto immediatamente dopo Count, prima di un'altra ricerca.
- Due pile di 50 producono 2 items e 100 units.

### Continuare solo se la quantità è sufficiente

```vb
# Continuare solo se la quantità è sufficiente
#
# Esegue una ricerca e riassume le unità degli elementi trovati.
#
# Integer - la somma di max(1, Amount) degli oggetti trovati; ogni Mobile aggiunge 1. 0 nessuna
# corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount,
# FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.

SUB Main()
    # 100 è la soglia delle unità in questo esempio.
    # Si tratta di un controllo istantaneo, non di una prenotazione di articoli. Le quantità possono
    # variare tra la revisione e il trasferimento.

    # 100 è la soglia delle unità in questo esempio.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 100 è la soglia delle unità in questo esempio.
- Si tratta di un controllo istantaneo, non di una prenotazione di articoli. Le quantità possono variare tra la revisione e il trasferimento.

---

[ru](API-UO-CountEx) · [en](API-UO-CountEx-en) · [uk](API-UO-CountEx-uk) · [de](API-UO-CountEx-de) · [fr](API-UO-CountEx-fr) · [it](API-UO-CountEx-it) · [es](API-UO-CountEx-es) · [zh-tw](API-UO-CountEx-zh-tw) · [ja](API-UO-CountEx-ja) · [ko](API-UO-CountEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

# UO.Drop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Esegue un trasferimento completo dell'oggetto specificato, per impostazione predefinita al suolo sotto il personaggio.

## Sintassi esatta

```text
UO.Drop(ObjID:Any, Count:Any, X:Any, Y:Any, Z:Any) -> Any
UO.Drop(object:Any) -> Integer
UO.Drop(object:Any, count:Any) -> Integer
UO.Drop(object:Any, count:Any, destination:Any) -> Integer
```

## Parametri

- `object` — Serial di un elemento/carattere specifico: numero, hex/stringa decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; Controllare Exists prima di procedere.
- `ObjID` — Serial di un elemento/carattere specifico: numero, hex/stringa decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; Controllare Exists prima di procedere.
- `count` — Il numero di unità all'interno di uno stack. 0 o un valore negativo indica l'intero stack; il positivo è limitato dalla quantità disponibile. NON è il numero di stack che limita MassMove. In forma abbreviata senza count è uguale a 0.
- `Count` — Il numero di unità all'interno di uno stack. 0 o un valore negativo indica l'intero stack; il positivo è limitato dalla quantità disponibile. NON è il numero di stack che limita MassMove. In forma abbreviata senza count è uguale a 0.
- `destination` — Solo nella forma con tre argomenti: contenitore Serial o nome insieme AddObject; backpack/self/my scegli uno zaino, receiving/catchbag - SetCatchBag, e senza zaino. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sono validi se risolti nel contenitore corretto. ground o 0 seleziona chiaramente il terreno; -1 è il precedente selezionatore di zaini. Un nome sconosciuto o non specificato provoca un errore prima che l'elemento venga acquisito. Senza un argomento relativo alla destinazione, viene utilizzato lo zaino.
- `X` — Solo nella forma a cinque argomenti: mondo X destinazione sulla terra.
- `Y` — Mondo Y per la forma a cinque argomenti.
- `Z` — Altezza mondiale per la forma a cinque argomenti.

## Restituisce

Integer 1 - la richiesta di trasferimento completa è stata accettata dal cliente; 0 - fallito. Il modulo compatibile con cinque argomenti ha metadati Any, ma in realtà restituisce anche Integer 1/0. Questo non è un ripristino dello DragItem utilizzato in precedenza: usa DropItem per questo.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Moduli registrati con argomenti 1, 2, 3 e 5. Non esiste un modulo con quattro argomenti.
- Drop(item) trasferisce l'intera pila al suolo sottostante; Drop(item,count) specifica le unità; Drop(item,count,destination) consente il contenitore.
- Drop(item,count,X,Y,Z) significa sempre terra. Per un contenitore con coordinate Gump, utilizzare MoveItem.
- Si applicano restrizioni al sollevamento, DropCheckCoord e controlli del server. Il team non attende la conferma separata della consegna.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Esegue un trasferimento completo dell'oggetto specificato, per impostazione predefinita al suolo sotto il personaggio. Moduli registrati con argomenti 1, 2, 3 e 5. Non esiste un modulo con quattro argomenti. Drop(item) trasferisce l'intera pila al suolo sottostante; Drop(item,count) specifica le unità; Drop(item,count,destination) consente il contenitore. Drop(item,count,X,Y,Z) significa sempre terra. Per un contenitore con coordinate Gump, utilizzare MoveItem. Si applicano restrizioni al sollevamento, DropCheckCoord e controlli del server. Il team non attende la conferma separata della consegna.

```csharp
case "drop":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));
                    return InjectionValue.False;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. ExecuteClientApiCompatibility

Il metodo `ExecuteClientApiCompatibility` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 3. MoveItemChecked

Il metodo `MoveItemChecked` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetX`, `GetY`, `MoveItem`. Lo stato di `DropCheckCoord` viene letto o modificato.

```csharp
private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)
        {
            if (id == 0)
                return false;
            if (targetContainer == 0 && state.DropCheckCoord != 0)
            {
                int playerX = bridge.GetX(bridge.Self);
                int playerY = bridge.GetY(bridge.Self);
                if (Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2)
                {
                    SystemMessage("Drop cancelled: destination is more than 2 tiles away (DropCheckCoord is enabled).");
                    return false;
                }
            }

            return bridge.MoveItem(id, amount, targetContainer, x, y, z) != 0;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `MoveItemChecked`.

#### 4. GetX

Il metodo `GetX` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

#### 5. GetY

Il metodo `GetY` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

#### 6. MoveItem

Il metodo `MoveItem` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
return MoveItem(id, amount, destination);
        }
        public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `MoveItem`.

#### 7. MoveItem

Il metodo `MoveItem` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `GrabDelay` viene letto o modificato.

```csharp
public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            });
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `MoveItem`.

#### 8. MoveItem

Il metodo `MoveItem` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `GrabDelay` viene letto o modificato.

```csharp
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)
        {
            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `MoveItem`.

Risultato del comando esterno: Integer 1 - la richiesta di trasferimento completo è stata accettata dal client; 0 - fallito. Il modulo compatibile con cinque argomenti ha metadati Any, ma in realtà restituisce anche Integer 1/0. Questo non è un ripristino dello DragItem utilizzato in precedenza: usa DropItem per questo.


## Esempi

### L'intero stack è sotto i tuoi piedi

```vb
# L'intero stack è sotto i tuoi piedi
#
# Esegue un trasferimento completo dell'oggetto specificato, per impostazione predefinita al
# suolo sotto il personaggio.
#
# Integer 1 - la richiesta di trasferimento completa è stata accettata dal cliente; 0 - fallito.
# Il modulo compatibile con cinque argomenti ha metadati Any, ma in realtà restituisce anche
# Integer 1/0. Questo non è un ripristino dello DragItem utilizzato in precedenza: usa DropItem
# per questo.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # object=loot tramite AddObject, count=0 per impostazione predefinita.
    # Destinazione: il punto attuale del personaggio sul terreno.

    # object=loot tramite AddObject, count=0 per impostazione predefinita.
    VAR ok = UO.Drop('loot')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- object=loot tramite AddObject, count=0 per impostazione predefinita.
- Destinazione: il punto attuale del personaggio sul terreno.

### Cinque unità in uno zaino

```vb
# Cinque unità in uno zaino
#
# Esegue un trasferimento completo dell'oggetto specificato, per impostazione predefinita al
# suolo sotto il personaggio.
#
# Integer 1 - la richiesta di trasferimento completa è stata accettata dal cliente; 0 - fallito.
# Il modulo compatibile con cinque argomenti ha metadati Any, ma in realtà restituisce anche
# Integer 1/0. Questo non è un ripristino dello DragItem utilizzato in precedenza: usa DropItem
# per questo.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # count=5 unità di uno stack; destination=backpack.
    # Il terzo argomento qui è un contenitore, non X.

    # count=5 unità di uno stack; destination=backpack.
    VAR ok = UO.Drop('loot', 5, 'backpack')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- count=5 unità di uno stack; destination=backpack.
- Il terzo argomento qui è un contenitore, non X.

### Un punto chiaro sul terreno

```vb
# Un punto chiaro sul terreno
#
# Esegue un trasferimento completo dell'oggetto specificato, per impostazione predefinita al
# suolo sotto il personaggio.
#
# Integer 1 - la richiesta di trasferimento completa è stata accettata dal cliente; 0 - fallito.
# Il modulo compatibile con cinque argomenti ha metadati Any, ma in realtà restituisce anche
# Integer 1/0. Questo non è un ripristino dello DragItem utilizzato in precedenza: usa DropItem
# per questo.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # Sostituisci ObjID con il tuo serial; Count=0 intero stack; X/Y/Z=1445/1690/0.
    # Per questo modulo, il terzo valore è X. Non è necessario alcun Drag preliminare.

    # Sostituisci ObjID con il tuo serial; Count=0 intero stack; X/Y/Z=1445/1690/0.
    VAR ok = UO.Drop(0x40001234, 0, 1445, 1690, 0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sostituisci ObjID con il tuo serial; Count=0 intero stack; X/Y/Z=1445/1690/0.
- Per questo modulo, il terzo valore è X. Non è necessario alcun Drag preliminare.

---

[ru](API-UO-Drop) · [en](API-UO-Drop-en) · [uk](API-UO-Drop-uk) · [de](API-UO-Drop-de) · [fr](API-UO-Drop-fr) · [it](API-UO-Drop-it) · [es](API-UO-Drop-es) · [zh-tw](API-UO-Drop-zh-tw) · [ja](API-UO-Drop-ja) · [ko](API-UO-Drop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

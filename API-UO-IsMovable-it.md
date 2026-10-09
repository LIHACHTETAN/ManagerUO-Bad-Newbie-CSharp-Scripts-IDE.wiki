# UO.IsMovable

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Verifica i segni locali di portabilità di un oggetto noto secondo le regole di selezione Classic UO.

## Sintassi esatta

```text
UO.IsMovable(ObjID:Any) -> Integer
```

## Parametri

- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target.

## Restituisce

Integer 1 - L'oggetto non è stato rimosso, non è multi e non è bloccato dalla regola del peso locale/Movable per gli oggetti a terra. Integer 0 - mobile, multi, oggetto sconosciuto/rimosso o oggetto bloccato a terra. 1 non garantisce il successo di Drag/MoveItem: intervallo, accesso, stato del cursore e decisione finale del server vengono controllati separatamente.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- A terra, un oggetto è considerato bloccato quando il suo peso registrato tiledata è maggiore di 90 e manca il flag del server Movable. Il peso 90 e inferiore non richiede questo flag.
- All'interno di un container non vale la regola di bloccare un oggetto a terra. Il peso di tiledata è un attributo di servizio qui, e non GetQuantity e non il peso attuale del carattere.
- Altra documentazione del cliente potrebbe avere descrizioni di peso diverse. La regola effettiva GameActions.PickUp di questo client è descritta qui.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Verifica i segni locali di portabilità di un oggetto noto secondo le regole di selezione Classic UO.

Moduli registrati:
```text
UO.IsMovable(ObjID:Any) -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. IsMovable

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
public int IsMovable(int id) => Invoke(() =>
            _world.Items.Get(unchecked((uint)id)) is Item item
            && !item.IsDestroyed && !item.IsMulti
            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsMovable`.

Integer 1 - L'oggetto non è stato rimosso, non è multi e non è bloccato dalla regola del peso locale/Movable per gli oggetti a terra. Integer 0 - mobile, multi, oggetto sconosciuto/rimosso o oggetto bloccato a terra. 1 non garantisce il successo di Drag/MoveItem: intervallo, accesso, stato del cursore e decisione finale del server vengono controllati separatamente.


## Esempi

### Controlla l'ultimo elemento senza spostarlo

```vb
# Controlla l'ultimo elemento senza spostarlo
#
# Verifica i segni locali di portabilità di un oggetto noto secondo le regole di selezione Classic UO.
#
# Integer 1 - l'articolo non viene eliminato, non multi e non bloccato dalla regola del peso locale/Movable per
# oggetti a terra. Integer 0 - mobile, multi, elemento sconosciuto/rimosso o
# oggetto bloccato a terra. 1 non garantisce il successo di Drag/MoveItem: portata, accesso,
# lo stato del cursore e la decisione finale del server vengono controllati separatamente.

SUB Main()
    # item - serial dell'ultimo articolo utilizzato. Il numero movable non è la sua quantità.
    # L'esempio non preleva nulla e non invia nulla al server.

    VAR item = UO.GetSerial('lastobject')
    VAR movable = UO.IsMovable(item)
    UO.Print('Locally movable 1/0: ' + STR(movable))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- item - serial dell'ultimo articolo utilizzato. Il numero movable non è la sua quantità.
- L'esempio non preleva nulla e non invia nulla al server.

### Stimare separatamente il segno e la distanza

```vb
# Stimare separatamente il segno e la distanza
#
# Verifica i segni locali di portabilità di un oggetto noto secondo le regole di selezione Classic UO.
#
# Integer 1 - l'articolo non viene eliminato, non multi e non bloccato dalla regola del peso locale/Movable per
# oggetti a terra. Integer 0 - mobile, multi, elemento sconosciuto/rimosso o
# oggetto bloccato a terra. 1 non garantisce il successo di Drag/MoveItem: portata, accesso,
# lo stato del cursore e la decisione finale del server vengono controllati separatamente.

SUB Main()
    # Per un articolo a terra, GetDistance mostra la portata nota del cliente.
    # Anche con movable=1 l'oggetto potrebbe essere troppo lontano. Un risultato positivo non lo è
    # autorizzazione del server per il trasferimento.

    VAR item = UO.GetSerial('lasttarget')
    IF UO.Exists(item) THEN
        VAR movable = UO.IsMovable(item)
        VAR distance = UO.GetDistance(item)
        UO.Print('Movable: ' + STR(movable))
        UO.Print('Distance: ' + STR(distance))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Per un articolo a terra, GetDistance mostra la portata nota del cliente.
- Anche con movable=1 l'oggetto potrebbe essere troppo lontano. Un risultato positivo non indica l'autorizzazione del server al trasferimento.

### Controlla l'intero stack trovato

```vb
# Controlla l'intero stack trovato
#
# Verifica i segni locali di portabilità di un oggetto noto secondo le regole di selezione Classic UO.
#
# Integer 1 - l'articolo non viene eliminato, non multi e non bloccato dalla regola del peso locale/Movable per
# oggetti a terra. Integer 0 - mobile, multi, elemento sconosciuto/rimosso o
# oggetto bloccato a terra. 1 non garantisce il successo di Drag/MoveItem: portata, accesso,
# lo stato del cursore e la decisione finale del server vengono controllati separatamente.

SUB Main()
    # FindType seleziona uno serial oro di qualsiasi colore nello zaino.
    # IsMovable controlla l'intero articolo. GetQuantity legge separatamente il numero di uno; risultato
    # IsMovable non sostituisce questo contatore.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.IsMovable(item) THEN
            VAR units = UO.GetQuantity(item)
            UO.Print('Selected stack units: ' + STR(units))
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FindType seleziona uno serial oro di qualsiasi colore nello zaino.
- IsMovable controlla l'intero articolo. GetQuantity legge separatamente il numero di uno; il risultato IsMovable non sostituisce questo contatore.

---

[ru](API-UO-IsMovable) · [en](API-UO-IsMovable-en) · [uk](API-UO-IsMovable-uk) · [de](API-UO-IsMovable-de) · [fr](API-UO-IsMovable-fr) · [it](API-UO-IsMovable-it) · [es](API-UO-IsMovable-es) · [zh-tw](API-UO-IsMovable-zh-tw) · [ja](API-UO-IsMovable-ja) · [ko](API-UO-IsMovable-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

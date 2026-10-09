# UO.GetDistance

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Misura la distanza in celle in base alle differenze massime X/Y. Questa è una stima geometrica senza pathfinding.

## Sintassi esatta

```text
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(id:String) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
UO.GetDistance(x:Integer, y:Integer) -> Integer
```

## Parametri

- `id` — Un argomento: serial o l'alias dell'oggetto caricato, la distanza alla quale vuoi arrivare.
- `ObjID` — Un argomento: serial o l'alias dell'oggetto caricato, la distanza alla quale vuoi arrivare.
- `x` — Due argomenti: destinazione mondiale. L'inizio è GetX(self), GetY(self).
- `y` — Due argomenti: destinazione mondiale. L'inizio è GetX(self), GetY(self).
- `id1` — Nella forma con tre argomenti: serial/alias dell'oggetto le cui coordinate fungono da origine.
- `x1` — Nella forma a quattro argomenti, le coordinate dell'origine. Nessun oggetto è necessario per questo modulo.
- `y1` — Nella forma a quattro argomenti, le coordinate dell'origine. Nessun oggetto è necessario per questo modulo.
- `x2` — Nei moduli con tre/quattro argomenti, le coordinate finali. Non confonderli con serial del secondo oggetto.
- `y2` — Nei moduli con tre/quattro argomenti, le coordinate finali. Non confonderli con serial del secondo oggetto.

## Restituisce

Integer - max(abs(x2-x1), abs(y2-y1)): orizzontale, verticale e diagonale rispetto a una cella adiacente hanno una distanza di 1. L'altezza e gli ostacoli Z non vengono presi in considerazione. Per lo sconosciuto serial, la forma con un argomento restituisce 0; per un oggetto esistente in assenza di un carattere - 65535. Per lo sconosciuto id1, la forma a tre argomenti utilizza (0,0), quindi controlla prima Exists(id1).

## Comportamento

- La forma a oggetto singolo utilizza il centro del raggio d'azione corrente World.RangeSize e l'ultima posizione nella coda dei passi del mob in movimento. Durante la guida il risultato potrebbe differire dal calcolo tramite GetX/GetY.
- I moduli delle coordinate funzionano con i numeri passati. Per le coordinate del gioco utilizzare la gamma 0..65535; I valori estremi Integer e il delta overflow non sono coordinate supportate.
- La squadra non promette che l'obiettivo sarà raggiungibile. Per muoverti è necessario MoveXY/NewMoveXY e controllarne il risultato; i muri possono allungare il percorso vero e proprio.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetDistance

Misura la distanza in celle in base alle differenze massime X/Y. Questa è una stima geometrica senza pathfinding. La forma a oggetto singolo utilizza il centro del raggio d'azione corrente World.RangeSize e l'ultima posizione nella coda dei passi del mob in movimento. Durante la guida il risultato potrebbe differire dal calcolo tramite GetX/GetY. I moduli delle coordinate funzionano con i numeri passati. Per le coordinate del gioco utilizzare la gamma 0..65535; i valori estremi Integer e la differenza di overflow non sono coordinate supportate. La squadra non promette che l'obiettivo sarà raggiungibile. Per muoverti è necessario MoveXY/NewMoveXY e controllarne il risultato; i muri possono allungare il percorso vero e proprio.

```csharp
public int GetDistance(string id) => GetDistance(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetDistance`.

#### 2. GetDistance

Il metodo `GetDistance` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetDistance`.

```csharp
public int GetDistance(int id) => bridge.GetDistance(id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetDistance`.

#### 3. GetDistance

Il metodo `GetDistance` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetX`, `GetY`.

```csharp
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetDistance`.

#### 4. GetDistance

Il metodo `GetDistance` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetDistance(int x1, int y1, int x2, int y2)
        {
            int dx = Math.Abs(x1 - x2);
            int dy = Math.Abs(y1 - y2);

            return Math.Max(dx, dy);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetDistance`.

#### 5. GetDistance

Il metodo `GetDistance` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetX`, `GetY`.

```csharp
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)
        {
            var obj1 = GetObject(id1);
            int x1 = bridge.GetX(obj1);
            int y1 = bridge.GetY(obj1);

            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetDistance`.

#### 6. GetDistance

Il metodo `GetDistance` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetHP`, `GetMaxHP`, `GetNotoriety`.

```csharp
return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }

        public int GetHP() => GetHP("self");
        public int GetHP(string id) => GetHP(GetObject(id));
        public int GetHP(int id) => bridge.GetHP(id);

        public int GetMaxHP() => GetMaxHP("self");
        public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
        public int GetMaxHP(int id) => bridge.GetMaxHP(id);

        public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
        public int GetNotoriety(int id) => bridge.GetNotoriety(id);

        private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetDistance`.

#### 7. ExecuteClientApiCompatibility

Il metodo `ExecuteClientApiCompatibility` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetDistance`.

```csharp
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 8. GetDistance

Il metodo `GetDistance` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetDistance`.

#### 9. GetX

Il metodo `GetX` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

#### 10. GetY

Il metodo `GetY` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

#### 11. GetHP

Il metodo `GetHP` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetHP`.

#### 12. GetMaxHP

Il metodo `GetMaxHP` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetMaxHP`.

#### 13. GetNotoriety

Il metodo `GetNotoriety` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetNotoriety`.

Risultato del comando esterno: Integer - max(abs(x2-x1), abs(y2-y1)): la distanza orizzontale, verticale e diagonale rispetto alla cella adiacente è di 1. L'altezza e gli ostacoli Z non vengono presi in considerazione. Per lo sconosciuto serial, la forma con un argomento restituisce 0; per un oggetto esistente in assenza di un carattere - 65535. Per lo sconosciuto id1, la forma a tre argomenti utilizza (0,0), quindi controlla prima Exists(id1).


## Esempi

### Controlla la distanza dal bersaglio

```vb
# Controlla la distanza dal bersaglio
#
# Misura la distanza in celle in base alle differenze massime X/Y. Questa è una stima geometrica
# senza pathfinding.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): orizzontale, verticale e diagonale rispetto a una cella
# adiacente hanno una distanza di 1. L'altezza e gli ostacoli Z non vengono presi in
# considerazione. Per lo sconosciuto serial, la forma con un argomento restituisce 0; per un
# oggetto esistente in assenza di un carattere - 65535. Per lo sconosciuto id1, la forma a tre
# argomenti utilizza (0,0), quindi controlla prima Exists(id1).

SUB Main()
    # target - serial, non type. Il controllo Exists impedisce che lo zero di un oggetto sconosciuto
    # venga scambiato per un bersaglio vicino.
    # distance<=2 controlla l'intervallo rispetto a X/Y. Visibilità e passabilità vengono
    # controllate separatamente.

    # target - serial, non type. Il controllo Exists impedisce che lo zero di un oggetto sconosciuto venga scambiato per un bersaglio vicino.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- target - serial, non type. Il controllo Exists impedisce che lo zero di un oggetto sconosciuto venga scambiato per un bersaglio vicino.
- distance<=2 controlla l'intervallo rispetto a X/Y. Visibilità e passabilità vengono controllate separatamente.

### Distanza tra due punti

```vb
# Distanza tra due punti
#
# Misura la distanza in celle in base alle differenze massime X/Y. Questa è una stima geometrica
# senza pathfinding.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): orizzontale, verticale e diagonale rispetto a una cella
# adiacente hanno una distanza di 1. L'altezza e gli ostacoli Z non vengono presi in
# considerazione. Per lo sconosciuto serial, la forma con un argomento restituisce 0; per un
# oggetto esistente in assenza di un carattere - 65535. Per lo sconosciuto id1, la forma a tre
# argomenti utilizza (0,0), quindi controlla prima Exists(id1).

SUB Main()
    # x1=100, y1=200, x2=103, y2=204. Le differenze sono 3 e 4.
    # Il risultato è 4, non 7 e non 5 euclideo.

    # x1=100, y1=200, x2=103, y2=204. Le differenze sono 3 e 4.
    VAR distance = UO.GetDistance(100, 200, 103, 204)
    UO.Print(STR(distance))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- x1=100, y1=200, x2=103, y2=204. Le differenze sono 3 e 4.
- Il risultato è 4, non 7 e non 5 euclideo.

### Parti dall'oggetto e dal tuo personaggio

```vb
# Parti dall'oggetto e dal tuo personaggio
#
# Misura la distanza in celle in base alle differenze massime X/Y. Questa è una stima geometrica
# senza pathfinding.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): orizzontale, verticale e diagonale rispetto a una cella
# adiacente hanno una distanza di 1. L'altezza e gli ostacoli Z non vengono presi in
# considerazione. Per lo sconosciuto serial, la forma con un argomento restituisce 0; per un
# oggetto esistente in assenza di un carattere - 65535. Per lo sconosciuto id1, la forma a tre
# argomenti utilizza (0,0), quindi controlla prima Exists(id1).

SUB Main()
    # I due argomenti x/y utilizzano la posizione corrente di self. I tre argomenti id1/x2/y2
    # consentono di specificare esplicitamente l'oggetto iniziale.
    # Con una posizione costante, entrambe le quantità sono uguali a 3. Le coordinate devono
    # rimanere entro i confini della mappa.

    # I due argomenti x/y utilizzano la posizione corrente di self. I tre argomenti id1/x2/y2 consentono di specificare esplicitamente l'oggetto iniziale.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY() + 1
    VAR fromSelf = UO.GetDistance(x, y)
    VAR fromObject = UO.GetDistance('self', x, y)
    UO.Print(STR(fromSelf) + ' / ' + STR(fromObject))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- I due argomenti x/y utilizzano la posizione corrente di self. I tre argomenti id1/x2/y2 consentono di specificare esplicitamente l'oggetto iniziale.
- Con una posizione costante, entrambe le quantità sono uguali a 3. Le coordinate devono rimanere entro i confini della mappa.

---

[ru](API-UO-GetDistance) · [en](API-UO-GetDistance-en) · [uk](API-UO-GetDistance-uk) · [de](API-UO-GetDistance-de) · [fr](API-UO-GetDistance-fr) · [it](API-UO-GetDistance-it) · [es](API-UO-GetDistance-es) · [zh-tw](API-UO-GetDistance-zh-tw) · [ja](API-UO-GetDistance-ja) · [ko](API-UO-GetDistance-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

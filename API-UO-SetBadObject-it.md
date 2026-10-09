# UO.SetBadObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Esclude dai seguenti percorsi e interroga i percorsi delle celle attorno agli oggetti del mondo caricati selezionati da graphic e hue.

## Sintassi esatta

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

## Parametri

- `ObjType` — Articolo Graphic/type, 0..65535. 0xFFFF o -1 consente qualsiasi tipo. Questo non è serial di un'istanza specifica.
- `Color` — Articolo Hue, 0..65535. 0xFFFF o -1 consente qualsiasi colore; 0 significa esattamente hue 0.
- `Radius` — Raggio nelle celle, 0..255 compreso. 0 esclude una cella articolo. R esclude il quadrato max(abs(dx),abs(dy)) <= R attorno ad esso, compresi i quadrati diagonali.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.

## Comportamento

- I parametri sono obbligatori. Un intervallo inappropriato provoca un errore di script anziché il troncamento silenzioso del numero.
- Le regole si accumulano nell'attuale runtime. Le regole di corrispondenza vengono combinate: il raggio più grande viene applicato a un elemento. ClearBadObjectList rimuove tutte queste regole.
- Vengono presi in considerazione gli elementi dinamici caricati con Container=0, comprese le porte a disposizione del cliente. Gli elementi all'interno dei contenitori, NPC e le mappe statiche non vengono selezionati da questo filtro. Per i caratteri utilizzare avoidMobiles, per le singole celle - SetBadLocation.
- Quando si avvia MoveXY/NewMoveXY/MoveXYZ/PMove o GetPathArray/GetPathArray3D, viene creata un'istantanea delle regole e delle posizioni degli elementi. Ulteriori modifiche al mondo e all'elenco non modificano questa istantanea; un nuovo lancio riceve nuovi dati.
- Il filtro non invia nulla al server, non forza il caricamento del contenuto nel contenitore chiuso e non modifica lo spostamento manuale. Le regole X/Y non prevedono una restrizione separata per Z.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Esclude dai seguenti percorsi e interroga i percorsi delle celle attorno agli oggetti del mondo caricati selezionati da graphic e hue.

Moduli registrati:
```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

I parametri sono obbligatori. Un intervallo inappropriato provoca un errore di script anziché il troncamento silenzioso del numero.

Frammento testato C#:
```csharp
case "setbadobject":
                {
                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);
                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");
                    state.BadObjects.Add(type + "," + hue + "," + radius);
                    return InjectionValue.Unit;
                }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ResolveType

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Le regole si accumulano nell'attuale runtime. Le regole di corrispondenza vengono combinate: il raggio più grande viene applicato a un elemento. ClearBadObjectList rimuove tutte queste regole.

Frammento testato C#:
```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ResolveType`.

#### 3. ResolveType

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Vengono presi in considerazione gli elementi dinamici caricati con Container=0, comprese le porte accessibili al cliente. Gli elementi all'interno dei contenitori, NPC e le mappe statiche non vengono selezionati da questo filtro. Per i caratteri utilizzare avoidMobiles, per le singole celle - SetBadLocation.

Frammento testato C#:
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

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Quando si avvia MoveXY/NewMoveXY/MoveXYZ/PMove o GetPathArray/GetPathArray3D, viene creata un'istantanea delle regole e delle posizioni degli elementi. Ulteriori modifiche al mondo e all'elenco non modificano questa istantanea; un nuovo lancio riceve nuovi dati.

Frammento testato C#:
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

#### 5. IsTargeting

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il filtro non invia nulla al server, non forza il caricamento del contenuto nel contenitore chiuso e non modifica lo spostamento manuale. Le regole X/Y non prevedono una restrizione separata per Z.

Frammento testato C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsTargeting`.

#### 6. GetWaitTargetQueue

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il filtro non invia nulla al server, non forza il caricamento del contenuto nel contenitore chiuso e non modifica lo spostamento manuale. Le regole X/Y non prevedono una restrizione separata per Z.

Frammento testato C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetWaitTargetQueue`.

#### 7. CancelTarget

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il filtro non invia nulla al server, non forza il caricamento del contenuto nel contenitore chiuso e non modifica lo spostamento manuale. Le regole X/Y non prevedono una restrizione separata per Z.

Frammento testato C#:
```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CancelTarget`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.


## Esempi

### Ignora oggetti di un certo tipo

```vb
# Ignora oggetti di un certo tipo
#
# Esclude dai seguenti percorsi e interroga i percorsi delle celle attorno agli oggetti del mondo caricati,
# selezionato da graphic e hue.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # ObjType=0x398C - esempio graphic: sostituisci con il tipo di ostacolo presente sul tuo server. Color=0xFFFF
    # sceglie qualsiasi colore; Radius=1 elimina il quadrato 3×3 attorno a ciascun elemento corrispondente.
    # NewMoveXY va cinque celle verso est, con X/Y esatto, a piedi, senza callback e con timeout=5000
    # signorina. ok=1 significa raggiungere l'obiettivo; 0 non conferma il bypass.

    UO.SetBadObject(0x398C, 0xFFFF, 1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 0, 5000)
    UO.Print(STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjType=0x398C - esempio graphic: sostituisci con il tipo di ostacolo presente sul tuo server. Color=0xFFFF seleziona qualsiasi colore; Radius=1 elimina il quadrato 3×3 attorno a ciascun elemento corrispondente.
- NewMoveXY va cinque celle verso est, con X/Y esatto, a piedi, senza callback e con timeout=5000 ms. ok=1 significa raggiungere l'obiettivo; 0 non conferma il bypass.

### Controlla il percorso con il colore esatto senza movimento

```vb
# Controlla il percorso con il colore esatto senza movimento
#
# Esclude dai seguenti percorsi e interroga i percorsi delle celle attorno agli oggetti del mondo caricati,
# selezionato da graphic e hue.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # Color=0x0044 seleziona solo questo hue e Radius=0 esclude solo la cella occupata dall'elemento.
    # ClearBadObjectList rimuove le precedenti regole di tipo e colore.
    # GetPathArray restituisce i record [x,y,z], inclusa l'origine. Un array vuoto significa
    # mancanza di un percorso completo alle attuali restrizioni. Il personaggio rimane al suo posto.

    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, 0x0044, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    UO.Print("Path records: " + STR(GetArrayLength(path)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Color=0x0044 seleziona solo questo hue e Radius=0 esclude solo la cella occupata dall'elemento. ClearBadObjectList rimuove le precedenti regole di tipo e colore.
- GetPathArray restituisce i record [x,y,z], inclusa l'origine. Un array vuoto significa che non esiste un percorso completo dati i vincoli attuali. Il personaggio rimane al suo posto.

### Escludi temporaneamente le celle di qualsiasi oggetto nel mondo

```vb
# Escludi temporaneamente le celle di qualsiasi oggetto nel mondo
#
# Esclude dai seguenti percorsi e interroga i percorsi delle celle attorno agli oggetti del mondo caricati,
# selezionato da graphic e hue.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # ObjType=-1 e Color=-1 - entrambi wildcard. Radius=0 esclude le celle di tutti gli elementi caricati
    # mondo, ma non NPC e non il contenuto delle borse.
    # La pulizia si applica alle richieste future. Lo path già ricevuto viene salvato; questo è un array di coordinate e
    # percorso non attivo.

    UO.SetBadObject(-1, -1, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.ClearBadObjectList()
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjType=-1 e Color=-1 - entrambi wildcard. Radius=0 esclude le celle di tutti gli oggetti del mondo caricati, ma non NPC e non il contenuto delle borse.
- La pulizia si applica alle richieste future. Lo path già ricevuto viene salvato; si tratta di una serie di coordinate, non del percorso attivo.

---

[ru](API-UO-SetBadObject) · [en](API-UO-SetBadObject-en) · [uk](API-UO-SetBadObject-uk) · [de](API-UO-SetBadObject-de) · [fr](API-UO-SetBadObject-fr) · [it](API-UO-SetBadObject-it) · [es](API-UO-SetBadObject-es) · [zh-tw](API-UO-SetBadObject-zh-tw) · [ja](API-UO-SetBadObject-ja) · [ko](API-UO-SetBadObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

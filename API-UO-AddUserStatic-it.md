# UO.AddUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge una voce statica personalizzata allo stato dello script locale. Il numerico graphic viene utilizzato per controllare localmente gli ostacoli con pathfinder; l'oggetto non viene creato sul server. Una chiamata a due argomenti con testo non numerato preserva i valori legacy e non aggiunge statico a pathfinder.

## Sintassi esatta

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```

## Parametri

- `StaticItem` — valore di testo numerico graphic o legacy.
- `WorldNum` — indice della mappa per la registrazione o statico locale.
- `graphic` — Statica ID da `0` a `65535`.
- `z` — altezza. Se aggiunto a pathfinder, il valore è limitato all'intervallo signed byte.
- `hue` — hue; quando aggiunto, è limitato all'intervallo da `0` a `65535`.
- `map` — indice della mappa; per l'elaborazione manager, l'intervallo è limitato a `0`–`255`.
- `x` — Statistiche utente mondiale X; Integer. Il manager accetta le coordinate all'interno della mappa attualmente caricata.
- `y` — Statistiche utente mondiale Y; Integer. Il manager accetta le coordinate all'interno della mappa attualmente caricata.

## Restituisce

ID positivo ha creato una voce. Per la forma a sei parametri, `graphic`, `x`, `y` o `map` negativi, così come `graphic` sopra `65535`, danno come risultato `-1`. ID può essere passato a `UO.UserStaticExists`, `UO.RemoveUserStatic` o utilizzato per controllare/eliminare una voce legacy. Lo stesso ID restituito non conferma che l'elettricità statica sarà visibile o applicata sul server.

## Comportamento

- - `UO.AddUserStatic('tree', 0)` - poiché `tree` non è un numero, memorizza una coppia di valori originali come record legacy nello stato runtime; pathfinder non lo usa.
- Una chiamata a due parametri con il numerico graphic aggiunge lo statico di questo graphic alle coordinate attuali del personaggio, con `z` e hue `0` del personaggio.
- Una chiamata a sei parametri aggiunge una statica con graphic, coordinate, altezza, hue e mappa specificati. Pathfinding ne tiene conto solo sulla carta attiva e in conformità con i flag graphic nel client tiledata.

Queste voci sono locali nel client di script: non creano un oggetto di gioco, non effettuano una richiesta di rete o modificano i dati di shard.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Aggiunge una voce statica personalizzata allo stato dello script locale. Il numero graphic viene utilizzato per il controllo locale degli ostacoli da parte di pathfinder; l'oggetto non viene creato sul server. Una chiamata a due argomenti con testo non numerato preserva i valori legacy e non aggiunge statico a pathfinder. In questa fase vengono chiamati `GetX`, `GetY`, `GetZ`. Lo stato di `NextUserStaticId`, `UserStatics` viene letto o modificato. I rami di errore lanciano NativeSubrutineException: le condizioni sono fornite nel codice. - `UO.AddUserStatic('tree', 0)` - poiché `tree` non è un numero, memorizza la coppia di valori originali come record legacy nello stato runtime; pathfinder non lo usa.
- Una chiamata a due parametri con il numerico graphic aggiunge lo statico di questo graphic alle coordinate attuali del personaggio, con `z` e hue `0` del personaggio.
- Una chiamata a sei parametri aggiunge una statica con graphic, coordinate, altezza, hue e mappa specificati. Pathfinding ne tiene conto solo sulla carta attiva e in conformità con i flag graphic nel client tiledata.

Queste voci sono locali nel client di script: non creano un oggetto di gioco, non effettuano una richiesta di rete o modificano i dati di shard.

```csharp
case "adduserstatic":
                {
                    int map = Arg(1, bridge.WorldNumber);
                    if (arguments[0].Kind != InjectionValueKind.Array)
                    {
                        int graphic = 0;
                        if (arguments[0].Kind == InjectionValueKind.String &&
                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))
                        {
                            int legacyId = state.NextUserStaticId++;
                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);
                            return new InjectionValue(legacyId);
                        }
                        graphic = arguments[0].Kind == InjectionValueKind.String
                            ? graphic
                            : NumberConversions.ToInt(arguments[0]);
                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),
                            bridge.GetZ(bridge.Self), 0, map));
                    }
                    if (arguments[0].Array.Length < 4)
                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");
                    InjectionValue[] item = arguments[0].Array;
                    return new InjectionValue(AddUserStatic(
                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),
                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));
                }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. Register

Il metodo `Register` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.UserStaticExists", (Func<InjectionValue, int>)UserStaticExists));
            metadata.Add(new NativeSubrutineDefinition("UO.AddUserStatic", 6, values => new InjectionValue(AddUserStatic(
                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))),
                new[] { "graphic", "x", "y", "z", "hue", "map" },
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 3. AddUserStatic

Il metodo `AddUserStatic` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `AddUserStatic`. Lo stato di `NextUserStaticId`, `UserStatics` viene letto o modificato.

```csharp
private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)
        {
            if (graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0)
                return -1;
            int id = state.NextUserStaticId++;
            state.UserStatics[id] = string.Join("|", graphic, x, y, z, hue, map);
            bridge.AddUserStatic(id, graphic, x, y, z, hue, map);
            return id;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `AddUserStatic`.

#### 4. AddUserStatic

Il metodo `AddUserStatic` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `AddUserStatic`.

#### 5. GetX

Il metodo `GetX` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

#### 6. GetY

Il metodo `GetY` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

#### 7. GetZ

Il metodo `GetZ` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetZ`.

#### 8. AddUserStatic

Il metodo `AddUserStatic` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `AddUserStatic`.

```csharp
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>
            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `AddUserStatic`.

Risultato del comando esterno: ID positivo del record creato. Per la forma a sei parametri, `graphic`, `x`, `y` o `map` negativi, così come `graphic` sopra `65535`, danno come risultato `-1`. ID può essere passato a `UO.UserStaticExists`, `UO.RemoveUserStatic` o utilizzato per controllare/eliminare una voce legacy. Lo stesso ID restituito non conferma che l'elettricità statica sarà visibile o applicata sul server.


## Esempi

### Salva la coppia come dati legacy; il testo StaticItem non crea un ostacolo per pathfinder.

```vb
# Salva la coppia come dati legacy; il testo StaticItem non crea un ostacolo per pathfinder.
#
# Aggiunge una voce statica personalizzata allo stato dello script locale. Il numerico graphic
# viene utilizzato per controllare localmente gli ostacoli con pathfinder; l'oggetto non viene
# creato sul server. Una chiamata a due argomenti con testo non numerato preserva i valori
# legacy e non aggiunge statico a pathfinder.
#
# ID positivo ha creato una voce. Per la forma a sei parametri, `graphic`, `x`, `y` o `map`
# negativi, così come `graphic` sopra `65535`, danno come risultato `-1`. ID può essere passato
# a `UO.UserStaticExists`, `UO.RemoveUserStatic` o utilizzato per controllare/eliminare una voce
# legacy. Lo stesso ID restituito non conferma che l'elettricità statica sarà visibile o
# applicata sul server.

SUB Main()
    # Salva la coppia come dati legacy; il testo StaticItem non crea un ostacolo per pathfinder.

    # Salva la coppia come dati legacy; il testo StaticItem non crea un ostacolo per pathfinder.
    VAR legacyId = UO.AddUserStatic('tree', 0)
    UO.Print(CStr(legacyId))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva la coppia come dati legacy; il testo StaticItem non crea un ostacolo per pathfinder.

### Il numero graphic viene aggiunto alla posizione del personaggio sulla mappa corrente.

```vb
# Il numero graphic viene aggiunto alla posizione del personaggio sulla mappa corrente.
#
# Aggiunge una voce statica personalizzata allo stato dello script locale. Il numerico graphic
# viene utilizzato per controllare localmente gli ostacoli con pathfinder; l'oggetto non viene
# creato sul server. Una chiamata a due argomenti con testo non numerato preserva i valori
# legacy e non aggiunge statico a pathfinder.
#
# ID positivo ha creato una voce. Per la forma a sei parametri, `graphic`, `x`, `y` o `map`
# negativi, così come `graphic` sopra `65535`, danno come risultato `-1`. ID può essere passato
# a `UO.UserStaticExists`, `UO.RemoveUserStatic` o utilizzato per controllare/eliminare una voce
# legacy. Lo stesso ID restituito non conferma che l'elettricità statica sarà visibile o
# applicata sul server.

SUB Main()
    # Il numero graphic viene aggiunto alla posizione del personaggio sulla mappa corrente.

    # Il numero graphic viene aggiunto alla posizione del personaggio sulla mappa corrente.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il numero graphic viene aggiunto alla posizione del personaggio sulla mappa corrente.

### Aggiungi esplicitamente static graphic locale alla posizione specificata e alla mappa specificata.

```vb
# Aggiungi esplicitamente static graphic locale alla posizione specificata e alla mappa
# specificata.
#
# Aggiunge una voce statica personalizzata allo stato dello script locale. Il numerico graphic
# viene utilizzato per controllare localmente gli ostacoli con pathfinder; l'oggetto non viene
# creato sul server. Una chiamata a due argomenti con testo non numerato preserva i valori
# legacy e non aggiunge statico a pathfinder.
#
# ID positivo ha creato una voce. Per la forma a sei parametri, `graphic`, `x`, `y` o `map`
# negativi, così come `graphic` sopra `65535`, danno come risultato `-1`. ID può essere passato
# a `UO.UserStaticExists`, `UO.RemoveUserStatic` o utilizzato per controllare/eliminare una voce
# legacy. Lo stesso ID restituito non conferma che l'elettricità statica sarà visibile o
# applicata sul server.

SUB Main()
    # Aggiungi esplicitamente static graphic locale alla posizione specificata e alla mappa
    # specificata.

    # Aggiungi esplicitamente static graphic locale alla posizione specificata e alla mappa specificata.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Aggiungi esplicitamente static graphic locale alla posizione specificata e alla mappa specificata.

---

[ru](API-UO-AddUserStatic) · [en](API-UO-AddUserStatic-en) · [uk](API-UO-AddUserStatic-uk) · [de](API-UO-AddUserStatic-de) · [fr](API-UO-AddUserStatic-fr) · [it](API-UO-AddUserStatic-it) · [es](API-UO-AddUserStatic-es) · [zh-tw](API-UO-AddUserStatic-zh-tw) · [ja](API-UO-AddUserStatic-ja) · [ko](API-UO-AddUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)

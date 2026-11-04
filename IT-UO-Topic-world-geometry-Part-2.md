[Українська](UO-Topic-world-geometry-Part-2) · [Русский](RU-UO-Topic-world-geometry-Part-2) · [English](EN-UO-Topic-world-geometry-Part-2) · [Deutsch](DE-UO-Topic-world-geometry-Part-2) · [Français](FR-UO-Topic-world-geometry-Part-2) · [Italiano](IT-UO-Topic-world-geometry-Part-2) · [Español](ES-UO-Topic-world-geometry-Part-2) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2) · [日本語](JA-UO-Topic-world-geometry-Part-2) · [한국어](KO-UO-Topic-world-geometry-Part-2)

# Mondo e geometria — 2

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Parti del riferimento

[1](IT-UO-Topic-world-geometry) · [2](IT-UO-Topic-world-geometry-Part-2)

## Riferimento completo dei comandi

---

<a name="uo-getz"></a>
## UO.GetZ

[Українська](UO-Topic-world-geometry-Part-2#uogetz) · [Русский](RU-UO-Topic-world-geometry-Part-2#uogetz) · [English](EN-UO-Topic-world-geometry-Part-2#uogetz) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uogetz) · [Français](FR-UO-Topic-world-geometry-Part-2#uogetz) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uogetz) · [Español](ES-UO-Topic-world-geometry-Part-2#uogetz) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uogetz) · [日本語](JA-UO-Topic-world-geometry-Part-2#uogetz) · [한국어](KO-UO-Topic-world-geometry-Part-2#uogetz)

<a name="uo-getz-firme-c"></a>
### Firme C#

```csharp
int UO.GetZ();
int UO.GetZ(object? id);
```

Legge il campo Z dell'oggetto caricato o del carattere corrente.

<a name="uo-getz-parametri"></a>
### Parametri

- `id` è il Serial/ID dell'oggetto, non graphic/type. Numero, stringa esadecimale, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. La forma registrata senza argomenti utilizza self.

<a name="uo-getz-valore-restituito"></a>
### Valore restituito

int è l'altezza di Z. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è una coordinata valida. L'altezza può essere negativa; Questo non è un livello di attrezzatura o un indice statico.

<a name="uo-getz-comportamento"></a>
### Comportamento

- Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.
- Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di una particolare azione.
- Per un personaggio o un oggetto a terra, questa è la coordinata del mondo. L'oggetto all'interno del contenitore ha una posizione X/Y all'interno del gump; il comando non li traduce nelle coordinate mondiali del proprietario.
- Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

<a name="uo-getz-esempio-csx"></a>
### Esempio .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

<a name="uo-getz-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getz-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetZ();
UO.Print("GetZ: " + Convert.ToString(result));
```

<a name="uo-getz-1-leggi-le-tue-coordinate---script-diretto"></a>
#### 1. Leggi le tue coordinate - script diretto

**Parametri e flusso di esecuzione:**

- La forma senza argomento seleziona self, il carattere corrente.
- la posizione contiene l'altezza di Z, non serial.

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

<a name="uo-getz-2-confronta-con-il-carattere-selezionato---funzione-script"></a>
#### 2. Confronta con il carattere selezionato - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget dovrebbe puntare al personaggio o all'oggetto caricato a terra.
- delta: differenza lungo un asse. Non è la lunghezza del percorso; il valore potrebbe essere negativo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getz-3-ricorda-il-punto-e-confronta-più-tardi-classe-di-script"></a>
#### 3. Ricorda il punto e confronta più tardi: classe di script

**Parametri e flusso di esecuzione:**

- id="self" è una forma esplicita di selezione dei caratteri. UO.Wait=500 millisecondi.
- Il confronto mostra la variazione solo nell'asse Z. Le modifiche nell'altro asse o nella rotazione non vengono qui prese in considerazione.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getz-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getz-uogetz--uogetz"></a>
#### `UO.GetZ()` — `UO.GetZ()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](IT-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetz).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuogetz): `GetZ("self")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```

<a name="uo-getz-uogetzid--uogetzany"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Any)`

**Parametri:** `id` (Any/Integer/String)

**Risultato:** `int` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a name="uo-getz-uogetzid--uogetzinteger"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Integer)`

**Parametri:** `id` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](IT-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetz-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```

<a name="uo-getz-uogetzid--uogetzstring"></a>
#### `UO.GetZ(id)` — `UO.GetZ(String)`

**Parametri:** `id` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuogetz).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](IT-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetz-1): `GetZ(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetZ(string id) => GetZ(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isminetile"></a>
## UO.IsMineTile

[Українська](UO-Topic-world-geometry-Part-2#uoisminetile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoisminetile) · [English](EN-UO-Topic-world-geometry-Part-2#uoisminetile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoisminetile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoisminetile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoisminetile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoisminetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoisminetile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoisminetile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoisminetile)

<a name="uo-isminetile-firme-c"></a>
### Firme C#

```csharp
int UO.IsMineTile(object? x, object? y);
```

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

<a name="uo-isminetile-parametri"></a>
### Parametri

- `x` — int X celle della carta corrente; coordinata mondiale, non un pixel dello schermo.
- `y` — int Y celle della carta corrente; coordinata mondiale, non un pixel dello schermo.

<a name="uo-isminetile-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 — è stato trovato un oggetto corrispondente alla condizione; 0 - non esiste un oggetto del genere oppure la cella/carta è inaccessibile.

<a name="uo-isminetile-comportamento"></a>
### Comportamento

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsMineTile: Statico/Multi con StaticFilters.IsRock o un nome contenente grotta, montagna o roccia, senza distinzione tra maiuscole e minuscole.
- Il controllo descrive i dati/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

<a name="uo-isminetile-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-isminetile-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="uo-isminetile-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="uo-isminetile-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsMineTile: Statico/Multi con StaticFilters.IsRock o un nome contenente grotta, montagna o roccia, senza distinzione tra maiuscole e minuscole.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isminetile-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il controllo descrive i dati/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isminetile-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-isminetile-uoisminetilex-y--uoisminetileanyany"></a>
#### `UO.IsMineTile(x, y)` — `UO.IsMineTile(Any,Any)`

**Parametri:** `x` (Any), `y` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMineTile`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoisminetile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`](IT-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeisminetile): `bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-istreetile"></a>
## UO.IsTreeTile

[Українська](UO-Topic-world-geometry-Part-2#uoistreetile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoistreetile) · [English](EN-UO-Topic-world-geometry-Part-2#uoistreetile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoistreetile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoistreetile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoistreetile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoistreetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoistreetile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoistreetile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoistreetile)

<a name="uo-istreetile-firme-c"></a>
### Firme C#

```csharp
int UO.IsTreeTile(object? x, object? y);
```

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

<a name="uo-istreetile-parametri"></a>
### Parametri

- `x` — int X celle della carta corrente; coordinata mondiale, non un pixel dello schermo.
- `y` — int Y celle della carta corrente; coordinata mondiale, non un pixel dello schermo.

<a name="uo-istreetile-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 — è stato trovato un oggetto corrispondente alla condizione; 0 - non esiste un oggetto del genere oppure la cella/carta è inaccessibile.

<a name="uo-istreetile-comportamento"></a>
### Comportamento

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsTreeTile: Statico/Multi riconosciuto da StaticFilters.IsTree.
- Il controllo descrive i dati/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

<a name="uo-istreetile-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-istreetile-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="uo-istreetile-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="uo-istreetile-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsTreeTile: Statico/Multi riconosciuto da StaticFilters.IsTree.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-istreetile-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il controllo descrive i dati/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-istreetile-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-istreetile-uoistreetilex-y--uoistreetileanyany"></a>
#### `UO.IsTreeTile(x, y)` — `UO.IsTreeTile(Any,Any)`

**Parametri:** `x` (Any), `y` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTreeTile`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoistreetile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`](IT-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeistreetile): `bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iswatertile"></a>
## UO.IsWaterTile

[Українська](UO-Topic-world-geometry-Part-2#uoiswatertile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoiswatertile) · [English](EN-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoiswatertile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoiswatertile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoiswatertile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoiswatertile)

<a name="uo-iswatertile-firme-c"></a>
### Firme C#

```csharp
int UO.IsWaterTile(object? x, object? y);
```

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

<a name="uo-iswatertile-parametri"></a>
### Parametri

- `x` — int X celle della carta corrente; coordinata mondiale, non un pixel dello schermo.
- `y` — int Y celle della carta corrente; coordinata mondiale, non un pixel dello schermo.

<a name="uo-iswatertile-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 — è stato trovato un oggetto corrispondente alla condizione; 0 - non esiste un oggetto del genere oppure la cella/carta è inaccessibile.

<a name="uo-iswatertile-comportamento"></a>
### Comportamento

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsWaterTile: Atterra con TileData.IsWet o un oggetto con graphic statico valido e bandiera IsWet.
- Il controllo descrive i dati/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

<a name="uo-iswatertile-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-iswatertile-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="uo-iswatertile-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="uo-iswatertile-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsWaterTile: Atterra con TileData.IsWet o un oggetto con graphic statico valido e bandiera IsWet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswatertile-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il controllo descrive i dati/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iswatertile-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-iswatertile-uoiswatertilex-y--uoiswatertileanyany"></a>
#### `UO.IsWaterTile(x, y)` — `UO.IsWaterTile(Any,Any)`

**Parametri:** `x` (Any), `y` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.IsWaterTile`](IT-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoiswatertile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`](IT-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeiswatertile): `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isworldcellpassable"></a>
## UO.IsWorldCellPassable

[Українська](UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [English](EN-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Français](FR-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Español](ES-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoisworldcellpassable)

<a name="uo-isworldcellpassable-firme-c"></a>
### Firme C#

```csharp
dynamic UO.IsWorldCellPassable(object? currX, object? currY, object? currZ, object? destX, object? destY, object? destZ, object? worldNum);
```

Controlla una transizione verso una cella del mondo adiacente e restituisce la bandiera passabile insieme all'altezza.

<a name="uo-isworldcellpassable-parametri"></a>
### Parametri

- `currX` — Coordinata X obbligatoria del mondo della cella sorgente. Intero 0..65535 all'interno della mappa caricata; questa non è una coordinata gump.
- `currY` — Coordinata Y obbligatoria del mondo della cella sorgente. Intero 0..65535 all'interno della mappa caricata; questa non è una coordinata gump.
- `currZ` - Altezza iniziale obbligatoria −128..127. Questa è l'altezza del mondo, non il numero del piano. L'altezza non valida viene rifiutata e non tagliata.
- `destX` — Coordinata X obbligatoria del mondo della cella bersaglio. Intero 0..65535 all'interno della mappa caricata; questa non è una coordinata gump.
- `destY` — Coordinata Y obbligatoria del mondo della cella bersaglio. Intero 0..65535 all'interno della mappa caricata; questa non è una coordinata gump.
- `destZ` - Ingresso obbligatorio Z di riserva, solitamente CurrZ. Questa non è una var: la variabile non cambia e non imposta il floor richiesto. Leggi l'altezza calcolata dal risultato [1]. Questo ponte restituisce sempre la sua altezza; l'argomento è necessario per la compatibilità con la forma Pascal.
- `worldNum` — Numero della carta obbligatoria: UO.WorldNum(). Viene controllata solo la mappa corrente con dimensioni note; L'altra mappa non verrà caricata.

<a name="uo-isworldcellpassable-valore-restituito"></a>
### Valore restituito

Matrice di due int: [0] - passabilità, 1 (condizione soddisfatta), 0 (condizione non soddisfatta); [1] - calcolato Z. Solo il primo elemento è logico. L'array stesso non può essere paragonato a true. L'altezza 0/negativo è accettabile; per [0]=0 l'altezza non dimostra la raggiungibilità. Il rifiuto degli argomenti restituisce [0, CurrZ].

<a name="uo-isworldcellpassable-comportamento"></a>
### Comportamento

- Nessun movimento, apertura di porte, mirino o pacchetti di rete. Viene letta la geometria locale esistente; il server potrebbe successivamente rifiutare il passaggio. Due richieste possono vedere stati diversi.
- La cella adiacente è accettata (la differenza X/Y non è superiore a 1). Bersaglio più distante, uscita dalla mappa, assenza di un personaggio/carta e IsDestroyed dare un rifiuto prima del calcolo. Per un percorso completo, utilizzare GetPathArray o NewMoveXY.
- Lo stesso X/Y valido fornisce [1, CurrZ] senza controllo delle collisioni: nessun passaggio necessario. Questa non è una prova della capacità di fuggire dalla gabbia. Le condizioni del personaggio e le attuali regole di Pathfinder influenzano il passo adiacente; senza geometria caricata potrebbe essere rifiutato.

<a name="uo-isworldcellpassable-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-isworldcellpassable-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-isworldcellpassable-1-controlla-la-cella-a-est-scrittura-diretta"></a>
#### 1. Controlla la cella a est: scrittura diretta

**Parametri e flusso di esecuzione:**

- x/y/z è la posizione iniziale, x+1/y è la cella adiacente, il sesto parametro z è la Z di riserva, l'ultimo è la carta corrente. result[0] viene controllato prima di utilizzare result[1].

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isworldcellpassable-2-leggi-z-senza-modificare-largomento-di-input---funzione-script"></a>
#### 2. Leggi Z senza modificare l'argomento di input - funzione script

**Parametri e flusso di esecuzione:**

- proposedZ rimane 0 dopo la chiamata. targetZ è preso dal risultato[1], non dall'argomento. In caso di fallimento, l'esempio non fa inferenze sull'altezza.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isworldcellpassable-3-funzione-completa-iscellopen---classe-di-script"></a>
#### 3. Funzione completa IsCellOpen - classe di script

**Parametri e flusso di esecuzione:**

- L'helper completo sotto Main accetta sorgente X/Y/Z, destinazione X/Y e mappa. Aggiunge il sesto argomento richiesto e restituisce solo int 1/0, non un array. Pertanto, il risultato di IsCellOpen può essere confrontato con true. Il codice non sposta il carattere.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isworldcellpassable-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-isworldcellpassable-uoisworldcellpassablecurrx-curry-currz-destx-desty-destz-worldnum--uoisworldcellpassableanyanyanyanyanyanyany"></a>
#### `UO.IsWorldCellPassable(currX, currY, currZ, destX, destY, destZ, worldNum)` — `UO.IsWorldCellPassable(Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `currX` (Any), `currY` (Any), `currZ` (Any), `destX` (Any), `destY` (Any), `destZ` (Any), `worldNum` (Any)

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-21).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgecheckworldstep): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "isworldcellpassable":

                {

                    int destinationZFallback = Arg(5);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6));

                    int passable = step.Length > 0 ? step[0] : 0;

                    int destinationZ = step.Length > 1 ? step[1] : destinationZFallback;

                    return new InjectionValue(new[] { new InjectionValue(passable), new InjectionValue(destinationZ) });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-losoptions"></a>
## UO.LOSOptions

[Українська](UO-Topic-world-geometry-Part-2#uolosoptions) · [Русский](RU-UO-Topic-world-geometry-Part-2#uolosoptions) · [English](EN-UO-Topic-world-geometry-Part-2#uolosoptions) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uolosoptions) · [Français](FR-UO-Topic-world-geometry-Part-2#uolosoptions) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uolosoptions) · [Español](ES-UO-Topic-world-geometry-Part-2#uolosoptions) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uolosoptions) · [日本語](JA-UO-Topic-world-geometry-Part-2#uolosoptions) · [한국어](KO-UO-Topic-world-geometry-Part-2#uolosoptions)

<a name="uo-losoptions-firme-c"></a>
### Firme C#

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? value);
```

Legge o salva la maschera dei parametri locali LOS runtime.

<a name="uo-losoptions-parametri"></a>
### Parametri

- `value` - Opzionale int; nessun argomento di sola lettura. In questo thread, l'intervallo e i singoli bit non vengono controllati. Il minore byte (valore & 0xFF) seleziona l'algoritmo 1..4; altri valori del minore byte in CheckLosCell utilizzano l'algoritmo 3. Gli algoritmi 1/2 bloccano Muro e Invalicabile, 3 bloccano inoltre NoShoot e 4 abilitano NoShoot solo con 0x200 e consentono ostacoli finestra solo con 0x400. Il bit 0x100 controlla inoltre entrambe le celle laterali di ciascun passaggio del raggio diagonale per qualsiasi algoritmo selezionato. value=0 disabilita i controlli aggiuntivi CheckLosCell/diagonale, ma rimangono BadLocations e CheckWorldStep. Ad esempio 4+0x100+0x200+0x400 seleziona personalizzato con tre flag; setter conserva l'algoritmo originale int, non normalizzato.

<a name="uo-losoptions-valore-restituito"></a>
### Valore restituito

int - state.LosOptions dopo l'eventuale scrittura. Questo è un codice/maschera di parametro, non un bool e non il risultato di un controllo di visibilità.

<a name="uo-losoptions-comportamento"></a>
### Comportamento

- ExecuteClientApiCompatibility assegna lo stato. LosOptions dato un argomento e restituisce lo stesso campo. La chiamata non esegue CheckLOS e non controlla i muri.
- L'impostazione appartiene al runtime. Non garantisce la visibilità del server e non è un modo per superare gli ostacoli.
- L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato. Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.
- Il byte basso (valore & 0xFF) seleziona l'algoritmo 1..4; altri valori di byte bassi in CheckLosCell utilizzano l'algoritmo 3. Gli algoritmi 1/2 bloccano Muro e Invalicabile, 3 inoltre NoShoot e 4 abilita NoShoot solo con 0x200 e consente ostacoli Finestra solo con 0x400. Il bit 0x100 controlla inoltre entrambe le celle laterali di ciascun passaggio del raggio diagonale per qualsiasi algoritmo selezionato. value=0 disabilita i controlli aggiuntivi CheckLosCell/diagonale, ma rimangono BadLocations e CheckWorldStep. Ad esempio 4+0x100+0x200+0x400 seleziona personalizzato con tre flag; setter memorizza l'int originale, non l'algoritmo normalizzato.
- Un raggio di lunghezza diversa da zero legge solo _world.Map/World.Map attualmente caricato: tramite CheckWorldStep è necessario WorldNum == _world.MapIndex e un Player.Pathfinder live. Un altro aspetto non è caricato o richiesto; non c'è mappa/personaggio/esploratore oppure il passaggio non è disponibile - 0. Escludendo X/Y identici si salta l'intero ciclo di celle: con X/Y in 0..65535, WorldNum in 0..255 e abs(Zfrom-Zto)<=20 restituisce 1 anche senza carta caricata o con un numero di carta diverso. Questa non è una prova della geometria o della raggiungibilità. Il risultato è locale, non una soluzione server LOS.
- CheckLosCell ignora il Land/Static/Multi/Item caricato di una cella. Blocchi di terra invalicabili con abs(rayZ-land.Z)<=20. I flag Static/Multi/Item sono validi solo nell'intervallo tile.Z-2 .. tile.Z+max(1,Height)+2; La finestra personalizzata consentita viene saltata finché non viene selezionato Muro/Invalicabile/NoShoot. Il raggio X/Y utilizza Bresenham, massimo 4096 passi; Z è presa dalle superfici CheckWorldStep, non interpolata su Zto, la tolleranza dell'altezza finale è 20.

<a name="uo-losoptions-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-losoptions-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-losoptions-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge o salva la maschera dei parametri locali LOS runtime.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="uo-losoptions-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteClientApiCompatibility assegna lo stato. LosOptions dato un argomento e restituisce lo stesso campo. La chiamata non esegue CheckLOS e non controlla i muri.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="uo-losoptions-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'impostazione appartiene al runtime. Non garantisce la visibilità del server e non è un modo per superare gli ostacoli.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-losoptions-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-losoptions-uolosoptions--uolosoptions"></a>
#### `UO.LOSOptions()` — `UO.LOSOptions()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-20).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a name="uo-losoptions-uolosoptionsvalue--uolosoptionsany"></a>
#### `UO.LOSOptions(value)` — `UO.LOSOptions(Any)`

**Parametri:** `value` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-20).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-privategettile"></a>
## UO.PrivateGetTile

[Українська](UO-Topic-world-geometry-Part-2#uoprivategettile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoprivategettile) · [English](EN-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoprivategettile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoprivategettile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoprivategettile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoprivategettile)

<a name="uo-privategettile-firme-c"></a>
### Firme C#

```csharp
string UO.PrivateGetTile(object? x, object? y, object? unknown, object? minTile, object? maxTile);
```

Cerca il primo graphic nell'intervallo specificato nella cella locale.

<a name="uo-privategettile-parametri"></a>
### Parametri

- `x` — coordinate mondiali int della mappa corrente.
- `y` — coordinate mondiali int della mappa corrente.
- `unknown` — Il parametro legacy int è conservato nella sintassi, ma il bridge non lo utilizza.
- `minTile` - int confini inclusivi graphic. L'ordine non cambia automaticamente; minTile>maxTile non corrisponde.
- `maxTile` - int confini inclusivi graphic. L'ordine non cambia automaticamente; minTile>maxTile non corrisponde.

<a name="uo-privategettile-valore-restituito"></a>
### Valore restituito

string "0xXXXX" del primo graphic corrispondente; "0x0000" - nessuna corrispondenza o mappa non caricata. Anche il reale graphic=0 ha questa rappresentazione.

<a name="uo-privategettile-comportamento"></a>
### Comportamento

- PrivateGetTile attraversa la catena TNext di tutti gli oggetti cella nell'ordine della mappa e confronta graphic>=minTile && graphic<=maxTile. Solo Statico non filtra e non tiene conto di hue/altezza.
- Nessuna richiesta Pathfinder/server. Per una geometria strutturata precisa, utilizzare GetWorldCell/ReadStaticsXY. La guardia di una carta mancante restituisce la precedente sentinella di non corrispondenza.

<a name="uo-privategettile-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-privategettile-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
UO.Print("PrivateGetTile: " + Convert.ToString(result));
```

<a name="uo-privategettile-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cerca il primo graphic nell'intervallo specificato nella cella locale.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

<a name="uo-privategettile-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- PrivateGetTile attraversa la catena TNext di tutti gli oggetti cella nell'ordine della mappa e confronta graphic>=minTile && graphic<=maxTile. Solo Statico non filtra e non tiene conto di hue/altezza.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

<a name="uo-privategettile-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Nessuna richiesta Pathfinder/server. Per una geometria strutturata precisa, utilizzare GetWorldCell/ReadStaticsXY. La guardia di una carta mancante restituisce la precedente sentinella di non corrispondenza.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-privategettile-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-privategettile-uoprivategettilex-y-unknown-mintile-maxtile--uoprivategettileintegerintegerintegerintegerinteger"></a>
#### `UO.PrivateGetTile(x, y, unknown, minTile, maxTile)` — `UO.PrivateGetTile(Integer,Integer,Integer,Integer,Integer)`

**Parametri:** `x` (Integer), `y` (Integer), `unknown` (Integer), `minTile` (Integer), `maxTile` (Integer)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`](IT-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoprivategettile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeprivategettile): `bridge.PrivateGetTile(x, y, unknown, minTile, maxTile)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)

            => bridge.PrivateGetTile(x, y, unknown, minTile, maxTile);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-readstaticsxy"></a>
## UO.ReadStaticsXY

[Українська](UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [English](EN-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Français](FR-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Español](ES-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoreadstaticsxy)

<a name="uo-readstaticsxy-firme-c"></a>
### Firme C#

```csharp
dynamic UO.ReadStaticsXY(object? x, object? y, object? worldNum);
```

Legge i record statici flat della carta corrente nella cella.

<a name="uo-readstaticsxy-parametri"></a>
### Parametri

- `x` — coordinate mondiali int della cella.
- `y` — coordinate mondiali int della cella.
- `worldNum` — numero int della carta corrente. Un'altra mappa non viene caricata e fornisce un array vuoto.

<a name="uo-readstaticsxy-valore-restituito"></a>
### Valore restituito

Array int, triple [graphic, Z, hue, graphic, Z, hue, ...]. Nessuna mappa/mancata corrispondenza WorldNum è un array vuoto.

<a name="uo-readstaticsxy-comportamento"></a>
### Comportamento

- Bridge.GetStaticTiles include Static, Multi e Item dalla catena TNext della cella; Sono esclusi i terreni. Questo non è un record Pascal o un array di record di tre elementi nidificati.
- Numero di record = ArrayLength(risultato)/3. Vengono letti solo i dati scaricati; non ci sono richieste di geometria sconosciuta al server.

<a name="uo-readstaticsxy-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-readstaticsxy-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-readstaticsxy-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge i record statici flat della carta corrente nella cella.

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

<a name="uo-readstaticsxy-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.GetStaticTiles include Static, Multi e Item dalla catena TNext della cella; Sono esclusi i terreni. Questo non è un record Pascal o un array di record di tre elementi nidificati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-readstaticsxy-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Numero di record = ArrayLength(risultato)/3. Vengono letti solo i dati scaricati; non ci sono richieste di geometria sconosciuta al server.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-readstaticsxy-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-readstaticsxy-uoreadstaticsxyx-y-worldnum--uoreadstaticsxyanyanyany"></a>
#### `UO.ReadStaticsXY(x, y, worldNum)` — `UO.ReadStaticsXY(Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `worldNum` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](IT-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetstatictiles): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "readstaticsxy":

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removeuserstatic"></a>
## UO.RemoveUserStatic

[Українська](UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [English](EN-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Français](FR-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Español](ES-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoremoveuserstatic)

<a name="uo-removeuserstatic-firme-c"></a>
### Firme C#

```csharp
dynamic UO.RemoveUserStatic(object? id);
```

Elimina il record statico dell'utente su ID.

<a name="uo-removeuserstatic-parametri"></a>
### Parametri

- `id` - int ID, restituito AddUserStatic; non graphic/type.

<a name="uo-removeuserstatic-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - il record è stato cancellato, 0 - ID mancante.

<a name="uo-removeuserstatic-comportamento"></a>
### Comportamento

- Primo stato.UserStatics.Rimuovi; solo se la cancellazione ha esito positivo, viene chiamato bridge.RemoveUserStatic(id). La cancellazione non si applica ai file di mappa statici standard.
- La geometria personalizzata locale viene rimossa dallo stato corrente. Gli elementi del server e gli altri elementi ID non cambiano.
- L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato. Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

<a name="uo-removeuserstatic-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-removeuserstatic-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.RemoveUserStatic(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-removeuserstatic-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Elimina il record statico dell'utente su ID.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

<a name="uo-removeuserstatic-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Primo stato.UserStatics.Rimuovi; solo se la cancellazione ha esito positivo, viene chiamato bridge.RemoveUserStatic(id). La cancellazione non si applica ai file di mappa statici standard.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removeuserstatic-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La geometria personalizzata locale viene rimossa dallo stato corrente. Gli elementi del server e gli altri elementi ID non cambiano.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removeuserstatic-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-removeuserstatic-uoremoveuserstaticid--uoremoveuserstaticany"></a>
#### `UO.RemoveUserStatic(id)` — `UO.RemoveUserStatic(Any)`

**Parametri:** `id` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-14).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeremoveuserstatic): `bridge.RemoveUserStatic(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "removeuserstatic":

                {

                    int id = Arg(0);

                    bool removed = state.UserStatics.Remove(id);

                    if (removed) bridge.RemoveUserStatic(id);

                    return new InjectionValue(removed ? 1 : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-userstaticexists"></a>
## UO.UserStaticExists

[Українська](UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Русский](RU-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [English](EN-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Français](FR-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Español](ES-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [日本語](JA-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [한국어](KO-UO-Topic-world-geometry-Part-2#uouserstaticexists)

<a name="uo-userstaticexists-firme-c"></a>
### Firme C#

```csharp
int UO.UserStaticExists(object? id);
```

Verifica la presenza di ID nei record statici dell'utente.

<a name="uo-userstaticexists-parametri"></a>
### Parametri

- `id` — int ID AddUserStatic; non graphic/type e non serial.

<a name="uo-userstaticexists-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - la chiave è nello stato. UserStatics, 0 - assente.

<a name="uo-userstaticexists-comportamento"></a>
### Comportamento

- Solo ContainsKey è selezionato nel dizionario di runtime. La visibilità di un oggetto sulla mappa, la creazione riuscita di un oggetto ponte e il mondo del server non vengono controllati.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.
- L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato. Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

<a name="uo-userstaticexists-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-userstaticexists-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.UserStaticExists(1);
UO.Print("UserStaticExists: " + Convert.ToString(result));
```

<a name="uo-userstaticexists-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Verifica la presenza di ID nei record statici dell'utente.

```csharp
UO.Print(UO.UserStaticExists(1));
```

<a name="uo-userstaticexists-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Solo ContainsKey è selezionato nel dizionario di runtime. La visibilità di un oggetto sulla mappa, la creazione riuscita di un oggetto ponte e il mondo del server non vengono controllati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-userstaticexists-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-userstaticexists-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-userstaticexists-uouserstaticexistsid--uouserstaticexistsany"></a>
#### `UO.UserStaticExists(id)` — `UO.UserStaticExists(Any)`

**Parametri:** `id` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UserStaticExists`](IT-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuouserstaticexists).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-worldnum"></a>
## UO.WorldNum

[Українська](UO-Topic-world-geometry-Part-2#uoworldnum) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoworldnum) · [English](EN-UO-Topic-world-geometry-Part-2#uoworldnum) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoworldnum) · [Français](FR-UO-Topic-world-geometry-Part-2#uoworldnum) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoworldnum) · [Español](ES-UO-Topic-world-geometry-Part-2#uoworldnum) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoworldnum) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoworldnum) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoworldnum)

<a name="uo-worldnum-firme-c"></a>
### Firme C#

```csharp
dynamic UO.WorldNum();
```

Legge il numero della carta corrente dal modello client.

<a name="uo-worldnum-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-worldnum-valore-restituito"></a>
### Valore restituito

int — indice della carta attuale del cliente, solitamente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Il server dell'utente può utilizzare un diverso set di carte. 0 è una mappa a tutti gli effetti, non è un segno di errore.

<a name="uo-worldnum-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-worldnum-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-worldnum-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.WorldNum();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-worldnum-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. Il numero della carta attuale viene memorizzato in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.WorldNum();
UO.Print("WorldNum: " + Convert.ToString(value));
```

<a name="uo-worldnum-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. Il numero della carta corrente viene utilizzato nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.WorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-worldnum-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
#### 3. Guarda il cambiamento in un secondo: lezione di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. UO.Wait(1000) dà una pausa in millisecondi tra gli scatti.
- La variazione confrontata è il numero della carta attuale. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.WorldNum();
        await Delay(1000);
        var after = UO.WorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-worldnum-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-worldnum-uoworldnum--uoworldnum"></a>
#### `UO.WorldNum()` — `UO.WorldNum()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](IT-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-x"></a>
## UO.X

[Українська](UO-Topic-world-geometry-Part-2#uox) · [Русский](RU-UO-Topic-world-geometry-Part-2#uox) · [English](EN-UO-Topic-world-geometry-Part-2#uox) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uox) · [Français](FR-UO-Topic-world-geometry-Part-2#uox) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uox) · [Español](ES-UO-Topic-world-geometry-Part-2#uox) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uox) · [日本語](JA-UO-Topic-world-geometry-Part-2#uox) · [한국어](KO-UO-Topic-world-geometry-Part-2#uox)

<a name="uo-x-firme-c"></a>
### Firme C#

```csharp
int UO.X();
```

Legge la coordinata X dal modello client.

<a name="uo-x-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-x-valore-restituito"></a>
### Valore restituito

int è la coordinata X dell'oggetto caricato. Per un personaggio/oggetto del mondo, questa è la cella del mondo; per un oggetto nella borsa, questa è la coordinata all'interno del contenitore. Un oggetto sconosciuto dà 0, ma è valido anche X=0.

<a name="uo-x-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-x-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-x-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.X();
UO.Print("X: " + Convert.ToString(result));
```

<a name="uo-x-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La coordinata x viene memorizzata in value.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.X();
UO.Print("X: " + Convert.ToString(value));
```

<a name="uo-x-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La coordinata x viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.X();
    UO.Print("Two tiles east would be X=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="uo-x-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
#### 3. Guarda il cambiamento in un secondo: lezione di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. UO.Wait(1000) dà una pausa in millisecondi tra gli scatti.
- La variazione viene confrontata: la coordinata X. L'esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.X();
        await Delay(1000);
        var after = UO.X();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-x-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-x-uox--uox"></a>
#### `UO.X()` — `UO.X()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [X]`](IT-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoregistercharactergetteraliases-x).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetX(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-y"></a>
## UO.Y

[Українська](UO-Topic-world-geometry-Part-2#uoy) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoy) · [English](EN-UO-Topic-world-geometry-Part-2#uoy) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoy) · [Français](FR-UO-Topic-world-geometry-Part-2#uoy) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoy) · [Español](ES-UO-Topic-world-geometry-Part-2#uoy) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoy) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoy) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoy)

<a name="uo-y-firme-c"></a>
### Firme C#

```csharp
int UO.Y();
```

Legge la coordinata Y dal modello client.

<a name="uo-y-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-y-valore-restituito"></a>
### Valore restituito

int — Coordinata Y dell'oggetto caricato. Per un personaggio/oggetto del mondo questa è la cella del mondo, per un oggetto nella borsa questa è la posizione all'interno del contenitore. Un oggetto sconosciuto dà 0.

<a name="uo-y-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-y-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-y-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Y();
UO.Print("Y: " + Convert.ToString(result));
```

<a name="uo-y-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La coordinata y viene memorizzata in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.Y();
UO.Print("Y: " + Convert.ToString(value));
```

<a name="uo-y-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La coordinata y viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Y();
    UO.Print("Two tiles south would be Y=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="uo-y-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
#### 3. Guarda il cambiamento in un secondo: lezione di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. UO.Wait(1000) dà una pausa in millisecondi tra gli scatti.
- La variazione viene confrontata: la coordinata Y. L'esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Y();
        await Delay(1000);
        var after = UO.Y();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-y-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-y-uoy--uoy"></a>
#### `UO.Y()` — `UO.Y()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Y]`](IT-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoregistercharactergetteraliases-y).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetY(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-z"></a>
## UO.Z

[Українська](UO-Topic-world-geometry-Part-2#uoz) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoz) · [English](EN-UO-Topic-world-geometry-Part-2#uoz) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoz) · [Français](FR-UO-Topic-world-geometry-Part-2#uoz) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoz) · [Español](ES-UO-Topic-world-geometry-Part-2#uoz) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoz) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoz) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoz)

<a name="uo-z-firme-c"></a>
### Firme C#

```csharp
int UO.Z();
```

Legge l'altezza Z dal modello client.

<a name="uo-z-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-z-valore-restituito"></a>
### Valore restituito

int è l'altezza dell'oggetto in unità mondiali, solitamente -128..127. Questo non è un numero di piano o un livello di attrezzatura. 0 può essere l'altezza effettiva o il risultato dell'assenza di un oggetto.

<a name="uo-z-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-z-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-z-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Z();
UO.Print("Z: " + Convert.ToString(result));
```

<a name="uo-z-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. L'altezza z viene memorizzata come valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.Z();
UO.Print("Z: " + Convert.ToString(value));
```

<a name="uo-z-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. L'altezza z viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Z();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        UO.Print("Height above land: " + Convert.ToString(value - land[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-z-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
#### 3. Guarda il cambiamento in un secondo: lezione di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. UO.Wait(1000) dà una pausa in millisecondi tra gli scatti.
- La variazione rispetto è l'altezza Z. L'esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Z();
        await Delay(1000);
        var after = UO.Z();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-z-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-z-uoz--uoz"></a>
#### `UO.Z()` — `UO.Z()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`](IT-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregistercharactergetteraliases-z).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

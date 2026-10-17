[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Movimento

[UO.LimitMove](IT-API-UO-LimitMove) — Limite della distanza di movimento.


[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Movimento dei personaggi, costruzione del percorso, porte, ostacoli e ritardi nei passi. I comandi per spostare gli oggetti si trovano in Oggetti → Moving Oggetti.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Follow | [UO.Follow](IT-UO-Topic-movement#uo-follow) - inseguimento dello sfondo, distanza e stop. |
| Move | [UO.Move](IT-UO-Topic-movement#uo-move) |
| MoveXY | [UO.MoveXY](IT-UO-Topic-movement#uo-movexy) |
| MoveXYZ | [UO.MoveXYZ](IT-UO-Topic-movement#uo-movexyz) |
| NewMoveXY | [UO.NewMoveXY](IT-UO-Topic-movement-Part-2#uo-newmovexy) |
| Step | [UO.Step](IT-UO-Topic-movement-Part-2#uo-step) |
| StepQ | [UO.StepQ](IT-UO-Topic-movement-Part-2#uo-stepq) |
| PMove | [UO.PMove](IT-UO-Topic-movement-Part-2#uo-pmove) |
| Direction | [UO.Direction](IT-UO-Topic-movement#uo-direction) |
| CalcDir | [UO.CalcDir](IT-UO-Topic-movement#uo-calcdir) |
| AlwaysRun | [UO.AlwaysRun](IT-UO-Topic-movement#uo-alwaysrun) |
| Ricerca del percorso | [UO.GetPathArray](IT-UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](IT-UO-Topic-movement#uo-getpatharray3d) · [UO.NewMoveXY](IT-UO-Topic-movement-Part-2#uo-newmovexy) |
| GetPathArray | [UO.GetPathArray](IT-UO-Topic-movement#uo-getpatharray) |
| GetPathArray3D | [UO.GetPathArray3D](IT-UO-Topic-movement#uo-getpatharray3d) |
| ClientPath | [UO.ClientPath](IT-UO-Topic-profiles-configuration#uo-clientpath) - percorso della cartella del client, non il percorso del gioco; vedere Profili e configurazione. |
| Doors | [UO.OpenDoor](IT-UO-Topic-movement-Part-2#uo-opendoor) · [UO.LastStepQUsedDoor](IT-UO-Topic-movement#uo-laststepquseddoor) · [UO.moveOpenDoor](IT-UO-Topic-movement-Part-2#uo-moveopendoor) |
| Obstacles | [UO.IsWorldCellPassable](IT-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable) · [UO.SetBadLocation](IT-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.moveThroughNPC](IT-UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveThroughCorner](IT-UO-Topic-movement-Part-2#uo-movethroughcorner) |
| Impostazioni movimento | [UO.moveCheckStamina](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveTurnCost](IT-UO-Topic-movement-Part-2#uo-moveturncost) · [UO.moveBetweenTwoCorners](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) |
| Predicted X / Y / Z | [UO.PredictedX](IT-UO-Topic-movement-Part-2#uo-predictedx) · [UO.PredictedY](IT-UO-Topic-movement-Part-2#uo-predictedy) · [UO.PredictedZ](IT-UO-Topic-movement-Part-2#uo-predictedz) |
| Temporizzatori di movimento | [UO.GetRunMountTimer](IT-UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](IT-UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](IT-UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Movimento

[UO.Move](IT-UO-Topic-movement#uo-move) · [UO.MoveXY](IT-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](IT-UO-Topic-movement#uo-movexyz) · [UO.NewMoveXY](IT-UO-Topic-movement-Part-2#uo-newmovexy) · [UO.Step](IT-UO-Topic-movement-Part-2#uo-step) · [UO.StepQ](IT-UO-Topic-movement-Part-2#uo-stepq) · [UO.PMove](IT-UO-Topic-movement-Part-2#uo-pmove) · [UO.MoveOn](IT-UO-Topic-movement#uo-moveon) · [UO.MoveOff](IT-UO-Topic-movement#uo-moveoff) · [UO.MoverStop](IT-UO-Topic-movement#uo-moverstop) · [UO.CancelMove](IT-UO-Topic-movement#uo-cancelmove) · [UO.Moving](IT-UO-Topic-movement#uo-moving) · [UO.IsMoving](IT-UO-Topic-movement#uo-ismoving) · [UO.GetRun](IT-UO-Topic-movement#uo-getrun) · [UO.IsRunning](IT-UO-Topic-movement#uo-isrunning) · [UO.AlwaysRun](IT-UO-Topic-movement#uo-alwaysrun) · [UO.FixWalk](IT-UO-Topic-movement#uo-fixwalk)

### Direction

[UO.Dir](IT-UO-Topic-movement#uo-dir) · [UO.Direction](IT-UO-Topic-movement#uo-direction) · [UO.GetDir](IT-UO-Topic-movement#uo-getdir) · [UO.GetDirection](IT-UO-Topic-movement#uo-getdirection) · [UO.CalcDir](IT-UO-Topic-movement#uo-calcdir) · [UO.PredictedDirection](IT-UO-Topic-movement-Part-2#uo-predicteddirection)

### Ricerca del percorso

[UO.GetPathArray](IT-UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](IT-UO-Topic-movement#uo-getpatharray3d) · [UO.AddStep](IT-UO-Topic-movement#uo-addstep) · [UO.AddDir](IT-UO-Topic-movement#uo-adddir)

### Porte

[UO.OpenDoor](IT-UO-Topic-movement-Part-2#uo-opendoor) · [UO.LastStepQUsedDoor](IT-UO-Topic-movement#uo-laststepquseddoor)

### Impostazioni di movimento

[UO.moveBetweenTwoCorners](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [UO.moveCheckStamina](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveOpenDoor](IT-UO-Topic-movement-Part-2#uo-moveopendoor) · [UO.moveThroughCorner](IT-UO-Topic-movement-Part-2#uo-movethroughcorner) · [UO.moveThroughNPC](IT-UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveTurnCost](IT-UO-Topic-movement-Part-2#uo-moveturncost)

### Previsto X / Y / Z

[UO.PredictedX](IT-UO-Topic-movement-Part-2#uo-predictedx) · [UO.PredictedY](IT-UO-Topic-movement-Part-2#uo-predictedy) · [UO.PredictedZ](IT-UO-Topic-movement-Part-2#uo-predictedz)

### Temporizzatori di movimento

[UO.GetRunMountTimer](IT-UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](IT-UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](IT-UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.NewMoveXY

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-movement-Part-2#uo-newmovexy)

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetPathArray3D

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-movement#uo-getpatharray3d)

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Parti del riferimento

[1](IT-UO-Topic-movement) · [2](IT-UO-Topic-movement-Part-2)

## Riferimento completo dei comandi

---

<a name="uo-adddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="uo-adddir-firme-c"></a>
### Firme C#

```csharp
void UO.AddDir(object? directions);
```

<a name="uo-adddir-parametri"></a>
### Parametri

- `directions` è una stringa salvata nell'elenco legacy. Il significato e il formato del valore dipendono dallo script compatibile che lo utilizza.

<a name="uo-adddir-valore-restituito"></a>
### Valore restituito

`void`. L'iscrizione aggiunta non costituisce conferma del movimento.

<a name="uo-adddir-comportamento"></a>
### Comportamento

- Il valore viene aggiunto all'elenco `AddDir` dello stato di runtime corrente. La chiamata stessa non trasmette un pacchetto di movimento, non sposta il carattere e non dispone di un getter pubblico documentato per leggere questo elenco.

<a name="uo-adddir-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-adddir-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="uo-adddir-1-salva-la-direzione-come-voce-compatibile-con-la-versione-precedente-senza-spostare-il-personaggio---sceneggiatura-diretta"></a>
#### 1. Salva la direzione come voce compatibile con la versione precedente senza spostare il personaggio. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salva la direzione come voce compatibile con la versione precedente senza spostare il personaggio.

```csharp
UO.AddDir("E");
```

<a name="uo-adddir-2-passa-il-valore-dalla-variabile-allelenco-legacy-adddir---funzione-di-script"></a>
#### 2. Passa il valore dalla variabile all'elenco legacy AddDir. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa il valore dalla variabile all'elenco legacy AddDir.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="uo-adddir-3-ogni-chiamata-aggiunge-unaltra-voce-di-stringa-allo-stato-di-runtime---lezione-di-sceneggiatura"></a>
#### 3. Ogni chiamata aggiunge un'altra voce di stringa allo stato di runtime. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Ogni chiamata aggiunge un'altra voce di stringa allo stato di runtime.
- Anche la procedura ausiliaria non invia un comando di movimento.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-adddir-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-adddir-uoadddirdirections--uoadddirany"></a>
#### `UO.AddDir(directions)` — `UO.AddDir(Any)`

**Parametri:** `directions` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-6#helper-685bbe2236caf830).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addstep"></a>
## UO.AddStep

[Українська](UO-Topic-movement#uo-addstep) · [Русский](RU-UO-Topic-movement#uo-addstep) · [English](EN-UO-Topic-movement#uo-addstep) · [Deutsch](DE-UO-Topic-movement#uo-addstep) · [Français](FR-UO-Topic-movement#uo-addstep) · [Italiano](IT-UO-Topic-movement#uo-addstep) · [Español](ES-UO-Topic-movement#uo-addstep) · [繁體中文](ZH-TW-UO-Topic-movement#uo-addstep) · [日本語](JA-UO-Topic-movement#uo-addstep) · [한국어](KO-UO-Topic-movement#uo-addstep)

<a name="uo-addstep-firme-c"></a>
### Firme C#

```csharp
void UO.AddStep(object? directions);
```

<a name="uo-addstep-parametri"></a>
### Parametri

- `directions` è il valore che il runtime converte in testo e aggiunge all'elenco di compatibilità `AddStep`. La direzione in sé non è interpretabile.

<a name="uo-addstep-valore-restituito"></a>
### Valore restituito

`void`. La chiamata non restituisce un valore e non conferma lo spostamento.

<a name="uo-addstep-comportamento"></a>
### Comportamento

- Ogni chiamata aggiunge una rappresentazione di stringa dell'argomento all'elenco `AddStep` dello stato di runtime corrente. Questa voce legacy non invia un comando di movimento e non dispone di un getter pubblico nell'implementazione corrente.

<a name="uo-addstep-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-addstep-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="uo-addstep-1-scrivere-il-valore-nellelenco-legacy-il-personaggio-non-si-muove---sceneggiatura-diretta"></a>
#### 1. Scrivere il valore nell'elenco legacy; il personaggio non si muove. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Scrivere il valore nell'elenco legacy; il personaggio non si muove.

```csharp
UO.AddStep(2);
```

<a name="uo-addstep-2-passa-valore-di-testo-viene-memorizzato-come-record-anziché-eseguito-come-direzione---funzione-di-script"></a>
#### 2. Passa valore di testo: viene memorizzato come record anziché eseguito come direzione. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa valore di testo: viene memorizzato come record anziché eseguito come direzione.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="uo-addstep-3-ogni-chiamata-aggiunge-una-voce-separata-a-addstep-del-runtime-corrente---lezione-di-sceneggiatura"></a>
#### 3. Ogni chiamata aggiunge una voce separata a AddStep del runtime corrente. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Ogni chiamata aggiunge una voce separata a AddStep del runtime corrente.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addstep-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-addstep-uoaddstepdirections--uoaddstepany"></a>
#### `UO.AddStep(directions)` — `UO.AddStep(Any)`

**Parametri:** `directions` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-1#helper-17111d5c209122e5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-alwaysrun"></a>
## UO.AlwaysRun

[Українська](UO-Topic-movement#uo-alwaysrun) · [Русский](RU-UO-Topic-movement#uo-alwaysrun) · [English](EN-UO-Topic-movement#uo-alwaysrun) · [Deutsch](DE-UO-Topic-movement#uo-alwaysrun) · [Français](FR-UO-Topic-movement#uo-alwaysrun) · [Italiano](IT-UO-Topic-movement#uo-alwaysrun) · [Español](ES-UO-Topic-movement#uo-alwaysrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-alwaysrun) · [日本語](JA-UO-Topic-movement#uo-alwaysrun) · [한국어](KO-UO-Topic-movement#uo-alwaysrun)

<a name="uo-alwaysrun-firme-c"></a>
### Firme C#

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? enabled);
```

Legge o modifica l'impostazione di funzionamento costante dell'attuale profilo ClassicUO.

<a name="uo-alwaysrun-parametri"></a>
### Parametri

- `enabled` - `0` disabilita il funzionamento costante; qualsiasi valore diverso da zero lo attiva.

<a name="uo-alwaysrun-valore-restituito"></a>
### Valore restituito

La forma senza argomenti restituisce `1` se l'impostazione è abilitata, `0` altrimenti. La forma dell'argomento restituisce `null`.

<a name="uo-alwaysrun-comportamento"></a>
### Comportamento

- Il valore viene letto dal profilo corrente. L'impostazione cambia `AlwaysRun` e salva il profilo corrente. Senza un profilo attivo, il getter restituisce `0` e il setter segnala un errore nel registro del client e non modifica l'impostazione.

<a name="uo-alwaysrun-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-alwaysrun-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.AlwaysRun();
UO.Print("AlwaysRun: " + Convert.ToString(result));
```

<a name="uo-alwaysrun-1-leggi-limpostazione-1-significa-che-il-funzionamento-costante-è-abilitato---sceneggiatura-diretta"></a>
#### 1. Leggi l'impostazione; 1 significa che il funzionamento costante è abilitato. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Leggi l'impostazione; 1 significa che il funzionamento costante è abilitato.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

<a name="uo-alwaysrun-2-abilita-la-corsa-costante-e-salva-le-impostazioni-del-profilo-corrente---funzione-di-script"></a>
#### 2. Abilita la corsa costante e salva le impostazioni del profilo corrente. - funzione di script

**Parametri e flusso di esecuzione:**

- Abilita la corsa costante e salva le impostazioni del profilo corrente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AlwaysRun(1);
    return null;
}
```

<a name="uo-alwaysrun-3-disabilita-lesecuzione-costante-solo-se-è-attualmente-abilitata---lezione-di-sceneggiatura"></a>
#### 3. Disabilita l'esecuzione costante solo se è attualmente abilitata. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Disabilita l'esecuzione costante solo se è attualmente abilitata.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-alwaysrun-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-alwaysrun-uoalwaysrun--uoalwaysrun"></a>
#### `UO.AlwaysRun()` — `UO.AlwaysRun()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.AlwaysRun`](IT-Runtime-Helpers-A#helper-ac455260eed42009).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun`](IT-Runtime-Helpers-A#helper-a4c9a7424f4cc4c4): `bridge.AlwaysRun()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int AlwaysRun() => bridge.AlwaysRun();
```

<a name="uo-alwaysrun-uoalwaysrunenabled--uoalwaysruninteger"></a>
#### `UO.AlwaysRun(enabled)` — `UO.AlwaysRun(Integer)`

**Parametri:** `enabled` (Integer)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.AlwaysRun`](IT-Runtime-Helpers-B#helper-be2e98974c040621).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun`](IT-Runtime-Helpers-4#helper-47521b8be5519992): `bridge.AlwaysRun(enabled)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-calcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="uo-calcdir-firme-c"></a>
### Firme C#

```csharp
int UO.CalcDir(object? xfrom, object? yfrom, object? xto, object? yto);
```

Calcola la direzione da un punto del mondo a un altro. Il personaggio non si muove.

<a name="uo-calcdir-parametri"></a>
### Parametri

- `xfrom` — Coordinata X del punto iniziale.
- `yfrom` — Coordinata Y del punto iniziale.
- `xto` — La coordinata di assegnazione X.
- `yto` — La coordinata di assegnazione Y.

<a name="uo-calcdir-valore-restituito"></a>
### Valore restituito

int — codice direzione: 0=nord, 1=nordest, 2=est, 3=sudest, 4=sud, 5=sudovest, 6=ovest, 7=nordovest. I punti corrispondenti danno 100. Questo non è un bool: 0 significa nord, non fallimento; 1 significa nord-est, non successo. Non passare 100 al comando passo come direzione.

<a name="uo-calcdir-comportamento"></a>
### Comportamento

- Calcola solo le coordinate: nessun batch, nessuna attesa, nessun caricamento della mappa, nessun controllo degli ostacoli, nessuna Z, nessuna mappa del mondo. La squadra non cerca un percorso percorribile e non garantisce il raggiungimento dell'obiettivo. I punti devono appartenere allo stesso sistema di coordinate; evitare gli ostacoli può allungare il percorso.
- Sono necessari tutti e quattro i parametri. Invia le coordinate mondiali int nell'intervallo documentato 0..65535. object? nella firma indica un adattatore universale, non il ID dell'articolo. Questi comandi non hanno valori predefiniti, coordinate all'interno del baule, quinto Z e sovraccarico con un oggetto.
- Si sottraggono le coordinate originali a quelle di destinazione, quindi si controllano i segni delle differenze. Y decrescente è il nord, X crescente è l'est. Se cambiano entrambe le coordinate, la diagonale viene scelta indipendentemente dall'entità delle differenze. Se entrambe le differenze sono zero - 100.

<a name="uo-calcdir-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-calcdir-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="uo-calcdir-1-calcolo-diretto---sceneggiatura-diretta"></a>
#### 1. Calcolo diretto - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Origine (100,100), destinazione (101,100): X aumenta, Y non cambia. Ritorni principali int 2 - est. Il comando di spostamento non viene chiamato.
- int — codice direzione: 0=nord, 1=nordest, 2=est, 3=sudest, 4=sud, 5=sudovest, 6=ovest, 7=nordovest. I punti corrispondenti danno 100. Questo non è un bool: 0 significa nord, non fallimento; 1 significa nord-est, non successo. Non passare 100 al comando passo come direzione.
- Si sottraggono le coordinate originali a quelle di destinazione, quindi si controllano i segni delle differenze. Y decrescente è il nord, X crescente è l'est. Se cambiano entrambe le coordinate, la diagonale viene scelta indipendentemente dall'entità delle differenze. Se entrambe le differenze sono zero - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="uo-calcdir-2-controllare-correttamente-il-risultato-è-una-funzione-dello-script"></a>
#### 2. Controllare correttamente il risultato è una funzione dello script

**Parametri e flusso di esecuzione:**

- Entrambi i punti sono uguali (100,100). direzione=100 significa una corrispondenza, quindi Main restituisce string "già lì". In punti diversi, funzionerà un altro ramo. Viene selezionato 100, non true.
- int — codice direzione: 0=nord, 1=nordest, 2=est, 3=sudest, 4=sud, 5=sudovest, 6=ovest, 7=nordovest. I punti corrispondenti danno 100. Questo non è un bool: 0 significa nord, non fallimento; 1 significa nord-est, non successo. Non passare 100 al comando passo come direzione.
- Si sottraggono le coordinate originali a quelle di destinazione, quindi si controllano i segni delle differenze. Y decrescente è il nord, X crescente è l'est. Se cambiano entrambe le coordinate, la diagonale viene scelta indipendentemente dall'entità delle differenze. Se entrambe le differenze sono zero - 100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-calcdir-3-analisi-completa-dello-script-classe-di-script"></a>
#### 3. Analisi completa dello script: classe di script

**Parametri e flusso di esecuzione:**

- Passando da (20,20) a (19,21), X diminuisce, Y aumenta: UO.CalcDir restituisce 5. RebuildDirection mostra tutti i rami di questo algoritmo e fornisce anche 5. Ritorni principali "5:5". Tutti e quattro i parametri dell'assistente hanno lo stesso significato di coordinate.
- int — codice direzione: 0=nord, 1=nordest, 2=est, 3=sudest, 4=sud, 5=sudovest, 6=ovest, 7=nordovest. I punti corrispondenti danno 100. Questo non è un bool: 0 significa nord, non fallimento; 1 significa nord-est, non successo. Non passare 100 al comando passo come direzione.
- Si sottraggono le coordinate originali a quelle di destinazione, quindi si controllano i segni delle differenze. Y decrescente è il nord, X crescente è l'est. Se cambiano entrambe le coordinate, la diagonale viene scelta indipendentemente dall'entità delle differenze. Se entrambe le differenze sono zero - 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-calcdir-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
#### `UO.CalcDir(xfrom, yfrom, xto, yto)` — `UO.CalcDir(Any,Any,Any,Any)`

**Parametri:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-3#helper-32ffd4a835a5d606).
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](IT-Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelmove"></a>
## UO.CancelMove

[Українська](UO-Topic-movement#uo-cancelmove) · [Русский](RU-UO-Topic-movement#uo-cancelmove) · [English](EN-UO-Topic-movement#uo-cancelmove) · [Deutsch](DE-UO-Topic-movement#uo-cancelmove) · [Français](FR-UO-Topic-movement#uo-cancelmove) · [Italiano](IT-UO-Topic-movement#uo-cancelmove) · [Español](ES-UO-Topic-movement#uo-cancelmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-cancelmove) · [日本語](JA-UO-Topic-movement#uo-cancelmove) · [한국어](KO-UO-Topic-movement#uo-cancelmove)

<a name="uo-cancelmove-firme-c"></a>
### Firme C#

```csharp
void UO.CancelMove();
```

Disabilita consentendo ulteriori movimenti da parte dello script tramite MoveOff.

<a name="uo-cancelmove-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-cancelmove-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-cancelmove-comportamento"></a>
### Comportamento

- Chiama MoveOff, che mette il runtime/manager nello stato MoveEnabled=false. Per abilitare nuovamente il movimento, è necessario MoveOn. Il comando non esegue il rollback dei passaggi già inviati.

<a name="uo-cancelmove-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-cancelmove-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="uo-cancelmove-1-negare-il-movimento-sceneggiatura-diretta"></a>
#### 1. Negare il movimento: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- I seguenti comandi di movimento rispettano la risoluzione disattivata.

```csharp
UO.CancelMove();
```

<a name="uo-cancelmove-2-consenti-nuovamente-il-movimento---funzione-script"></a>
#### 2. Consenti nuovamente il movimento - funzione script

**Parametri e flusso di esecuzione:**

- MoveOn ripristina esplicitamente la risoluzione.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="uo-cancelmove-3-arresto-protettivo-in-caso-di-assenza-di-connessione---classe-script"></a>
#### 3. Arresto protettivo in caso di assenza di connessione - Classe script

**Parametri e flusso di esecuzione:**

- Una connessione disconnessa viene utilizzata come condizione per impedire i passaggi successivi.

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelmove-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-cancelmove-uocancelmove--uocancelmove"></a>
#### `UO.CancelMove()` — `UO.CancelMove()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-0#helper-0b81f3e8d845601e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](IT-Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dir"></a>
## UO.Dir

[Українська](UO-Topic-movement#uo-dir) · [Русский](RU-UO-Topic-movement#uo-dir) · [English](EN-UO-Topic-movement#uo-dir) · [Deutsch](DE-UO-Topic-movement#uo-dir) · [Français](FR-UO-Topic-movement#uo-dir) · [Italiano](IT-UO-Topic-movement#uo-dir) · [Español](ES-UO-Topic-movement#uo-dir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-dir) · [日本語](JA-UO-Topic-movement#uo-dir) · [한국어](KO-UO-Topic-movement#uo-dir)

<a name="uo-dir-firme-c"></a>
### Firme C#

```csharp
int UO.Dir();
```

Legge la direzione del carattere dal modello client.

<a name="uo-dir-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-dir-valore-restituito"></a>
### Valore restituito

int — direzione mobile senza bit di corsa: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Per sconosciuto, mobile restituisce 0, che significa anche nord.

<a name="uo-dir-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-dir-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-dir-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Dir();
UO.Print("Dir: " + Convert.ToString(result));
```

<a name="uo-dir-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La direzione del personaggio viene memorizzata in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.Dir();
UO.Print("Dir: " + Convert.ToString(value));
```

<a name="uo-dir-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La direzione del carattere viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Dir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dir-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
#### 3. Guarda il cambiamento in un secondo: lezione di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. UO.Wait(1000) dà una pausa in millisecondi tra gli scatti.
- Cambiamento rispetto: direzione del personaggio. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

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
        var before = UO.Dir();
        await Delay(1000);
        var after = UO.Dir();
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
<a name="uo-dir-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-dir-uodir--uodir"></a>
#### `UO.Dir()` — `UO.Dir()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dir]`](IT-Runtime-Helpers-3#helper-313e2091bc968b14).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-direction"></a>
## UO.Direction

[Українська](UO-Topic-movement#uo-direction) · [Русский](RU-UO-Topic-movement#uo-direction) · [English](EN-UO-Topic-movement#uo-direction) · [Deutsch](DE-UO-Topic-movement#uo-direction) · [Français](FR-UO-Topic-movement#uo-direction) · [Italiano](IT-UO-Topic-movement#uo-direction) · [Español](ES-UO-Topic-movement#uo-direction) · [繁體中文](ZH-TW-UO-Topic-movement#uo-direction) · [日本語](JA-UO-Topic-movement#uo-direction) · [한국어](KO-UO-Topic-movement#uo-direction)

<a name="uo-direction-firme-c"></a>
### Firme C#

```csharp
int UO.Direction();
```

Legge la direzione del carattere dal modello client.

<a name="uo-direction-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-direction-valore-restituito"></a>
### Valore restituito

int — direzione mobile senza bit di corsa: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Per sconosciuto, mobile restituisce 0, che significa anche nord.

<a name="uo-direction-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-direction-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-direction-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Direction();
UO.Print("Direction: " + Convert.ToString(result));
```

<a name="uo-direction-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La direzione del personaggio viene memorizzata in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

<a name="uo-direction-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La direzione del carattere viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Direction();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-direction-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
#### 3. Guarda il cambiamento in un secondo: lezione di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. UO.Wait(1000) dà una pausa in millisecondi tra gli scatti.
- Cambiamento rispetto: direzione del personaggio. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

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
        var before = UO.Direction();
        await Delay(1000);
        var after = UO.Direction();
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
<a name="uo-direction-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-direction-uodirection--uodirection"></a>
#### `UO.Direction()` — `UO.Direction()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Direction]`](IT-Runtime-Helpers-2#helper-28f4310893d7bccc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fixwalk"></a>
## UO.FixWalk

[Українська](UO-Topic-movement#uo-fixwalk) · [Русский](RU-UO-Topic-movement#uo-fixwalk) · [English](EN-UO-Topic-movement#uo-fixwalk) · [Deutsch](DE-UO-Topic-movement#uo-fixwalk) · [Français](FR-UO-Topic-movement#uo-fixwalk) · [Italiano](IT-UO-Topic-movement#uo-fixwalk) · [Español](ES-UO-Topic-movement#uo-fixwalk) · [繁體中文](ZH-TW-UO-Topic-movement#uo-fixwalk) · [日本語](JA-UO-Topic-movement#uo-fixwalk) · [한국어](KO-UO-Topic-movement#uo-fixwalk)

<a name="uo-fixwalk-firme-c"></a>
### Firme C#

```csharp
void UO.FixWalk();
```

Stampa un avviso che la patch del client nativo legacy FixWalk non è richiesta da ClassicUO.

<a name="uo-fixwalk-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-fixwalk-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-fixwalk-comportamento"></a>
### Comportamento

- Il ramo ExecuteLegacyManualAlias chiama solo SystemMessage. Non corregge il movimento, la voce, i contenitori o il protocollo di rete.

<a name="uo-fixwalk-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-fixwalk-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FixWalk");
UO.FixWalk();
```

<a name="uo-fixwalk-1-avviso-di-compatibilità---script-diretto"></a>
#### 1. Avviso di compatibilità - Script diretto

**Parametri e flusso di esecuzione:**

- Il messaggio descrive la mancata necessità della vecchia patch.

```csharp
UO.FixWalk();
```

<a name="uo-fixwalk-2-procedura-di-chiamata---funzione-script"></a>
#### 2. Procedura di chiamata - funzione script

**Parametri e flusso di esecuzione:**

- La procedura di compatibilità non modifica il mondo di gioco.

```csharp
return  RunScenario();
 object? RunScenario()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixWalk();
}
```

<a name="uo-fixwalk-3-continuazione-dello-script---classe-di-script"></a>
#### 3. Continuazione dello script - Classe di script

**Parametri e flusso di esecuzione:**

- Dopo il messaggio diagnostico, l'esecuzione continua.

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
        UO.FixWalk();
        UO.Print("continued");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fixwalk-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-fixwalk-uofixwalk--uofixwalk"></a>
#### `UO.FixWalk()` — `UO.FixWalk()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-0#helper-06d9ae6e2892a47c).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-follow"></a>
## UO.Follow

Follow applica UO.LimitMove, moveCheckStamina, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost, moveExitOnDisconnect, moveBetweenTwoCorners e un’istantanea di SetBadLocation/SetBadObject. La distanza di avvicinamento 0 è valida anche per i personaggi ed è distinta da UO.LimitMove.

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-firme-c"></a>
### Firme C#

```csharp
int UO.Follow();
int UO.Follow(object? target);
int UO.Follow(object? target, object? distance);
int UO.Follow(object? target, object? distance, object? running);
int UO.Follow(object? target, object? distance, object? running, object? stopConditions);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running, object? stopConditions);
```

Abilita il tracciamento in background del carattere caricato/NPC o il movimento verso i punti X, Y, Z. Durante il movimento, il client controlla le condizioni di arresto trasmesse; lo script continua l'esecuzione immediatamente dopo la chiamata.

<a name="uo-follow-parametri"></a>
### Parametri

- `target` — Carattere seriale/NPC: int, stringa esadecimale/decimale, lasttarget o nome precedentemente salvato tramite AddObject. Queste non sono graphic/type o coordinate. Non puoi seguire te stesso o un oggetto. 0 smette di seguire. Senza argomenti, anche Follow() lo ferma; la vista non appare.
- `distance` — Tolleranza X/Y nelle celle: massima |dx| e |dy|. Per il carattere int 0..18, default 1; La differenza Z fino a 16 è accettabile. Per il punto int 0..18, l'argomento è obbligatorio: 0 richiede X/Y esatti, 2 consente di fermarsi entro due celle; Z deve corrispondere esattamente. Un valore non valido non sostituisce il comportamento precedente.
- `running` - Valore compatibile con bool: true/1 - corsa, false/0 - camminata; l'impostazione predefinita è true. Rimangono i limiti di velocità del server, resistenza, paralisi e ostacoli. Il flag non accelera i passaggi del server.
- `stopConditions` — Matrice opzionale di condizioni di arresto: quarto argomento per carattere, sesto per coordinate. Ogni elemento è un array di esattamente tre valori [campo, confronto, soglia]. campo e confronto sono stringhe, la soglia è int/double; true/false (1/0) sono adatti per i flag. L'attivazione di QUALSIASI condizione viene terminata da Follow (OR). Un array vuoto non aggiunge condizioni. Il numero di elementi non è limitato agli elementi fissi 3/5/10, ma è limitato dalla memoria; Gli elenchi di grandi dimensioni vengono controllati in blocchi. I campi e le unità consentiti sono elencati di seguito; un campo sconosciuto, un operatore o un modulo di matrice non valido provoca un errore prima che il precedente Follow venga sostituito.
- `x` - Solo moduli con argomenti 5/6: coordinate del mondo intero sulla mappa corrente, 0..65535 e all'interno dei confini della mappa caricata. Queste non sono coordinate window/gump o serial. Non è previsto alcun trasferimento su un'altra carta.
- `y` - Solo moduli con argomenti 5/6: coordinate del mondo intero sulla mappa corrente, 0..65535 e all'interno dei confini della mappa caricata. Queste non sono coordinate window/gump o serial. Non è previsto alcun trasferimento su un'altra carta.
- `z` — Solo forme con argomenti 5/6: altezza del mondo intero -128..127. Questa altezza è necessaria per il completamento, quindi specificare la Z della superficie disponibile del pavimento desiderato. Non ci sono valori "qualsiasi Z" separati o selezione automatica dell'altezza.

<a name="uo-follow-valore-restituito"></a>
### Valore restituito

int 1 (true) — la modalità seguente è stata accettata dal client o è stata completata una richiesta di arresto; int 0 (false) - non è stato caricato alcun personaggio adatto, il giocatore non è disponibile/morto, il bersaglio non è visibile, la distanza non è corretta o il client non supporta la squadra. Questo non è il risultato dell'arrivo, né serial, né il numero di passi. In C# utilizzare if (risultato != 0) o if (risultato == 1); il risultato è di tipo int, non bool. Errori di tipo/nome oggetto sconosciuto possono causare un errore di script. Per le coordinate, 0 significa anche X/Y/Z non valido o tolleranza. 1 significa accettare solo l'attività in background; l'arrivo e la futura occupazione devono ancora essere confermati.

<a name="uo-follow-comportamento"></a>
### Comportamento

- Esattamente una modalità Follow per cliente: carattere o coordinate. Una chiamata riuscita sostituisce nuovamente la destinazione e i parametri. Una sfida fallita non annulla il goal precedente. Per seguire un personaggio, questi deve essere già nella lista dei Mobiles caricati entro ClientViewRange; il punto delle coordinate potrebbe essere più lontano dalla vista.
- Quando si raggiunge una certa distanza dal personaggio, la camminata si interrompe, ma la modalità rimane attiva e riprende il movimento quando il bersaglio si allontana. Vicino al punto fiduciale, l'attività viene completata se vengono soddisfatte la tolleranza X/Y e la Z esatta. Il comando non segnala una raggiungibilità garantita del percorso una volta lanciato.
- Follow(), Follow(0), MoverStop(), il movimento manuale del mouse/freccia, un nuovo percorso di script o il seguito del client standard interromperanno questa modalità. Anche TerminateAll/Terminate("all") lo ferma. L'annullamento di uno script proprietario ancora in esecuzione lo interrompe Follow.
- Entrambe le modalità terminano quando la mappa o il personaggio cambiano, il giocatore muore o la connessione viene interrotta. Inoltre, seguire il personaggio si interrompe quando il bersaglio scompare dalla memoria/visualizzazione. La comparsa successiva di un bersaglio non attiva automaticamente la modalità: è necessario un nuovo Follow.
- La chiusura di IDE non interrompe la modalità. La terminazione normale di uno script in esecuzione lascia Follow abilitato. Una pausa dello script non è di per sé una pausa per quella modalità client; prima della pausa, usa Follow(0) quando il movimento deve fermarsi.
- Pathfinder calcola il percorso in blocchi nel flusso di gioco; una ricerca incompleta non viene riavviata. Per mobile il normale aggiornamento del percorso è limitato a 500 ms. Dopo un guasto o la conclusione di una rotta senza avvicinamento, i primi tre ritardi tra tentativi sono 1000 ms, quindi 2000, 4000 e un massimo di 5000 ms. Il contatore dei rimbalzi viene azzerato quando cambia il giocatore X/Y/Z o il bersaglio; la modifica del target può ridurre l'attesa fino a 500 ms. Non esiste un limite generale al numero di ripetizioni per un target mobile disponibile: la modalità può rimanere attiva senza spostarsi, quindi impostarla su trascorso o interromperla esplicitamente. L'attività di coordinate termina quando il percorso fallisce completamente.
- Campi distanza/tempo: distanza: distanza corrente dal bersaglio nelle celle max(abs(dx),abs(dy)); altezza - differenza assoluta Z in unità mondiali; trascorsi - millisecondi da quando questo Follow è stato accettato. distanza > 12 si ferma quando ci si sposta oltre 12 celle, trascorse >= 30000 - dopo 30 secondi. Un Follow ripetuto con successo riavvia nuovamente il conto alla rovescia.
- Lo stato del tuo personaggio: self.hp / self.mana / self.stam - valori attuali; self.hppercent / self.manapercent / self.stampercent - percentuali 0..100 dal massimo corrispondente. Massimo sconosciuto (<=0) significa valore sconosciuto: la condizione per questa caratteristica non viene attivata, piuttosto che ricevere il 0 fittizio.
- Campi logici per il tuo personaggio: self.poisoned (avvelenato), self.paralyzed (paralizzato), self.hidden (nascosto). Valori 1/0. Nell'array delle condizioni Follow, la regola per il campo "self.paralyzed" con l'operatore "=" e il valore true smette di seguire quando è paralizzato. Questo è il nome stringa del campo regola, non la variabile C# self.
- Campi obiettivo: target.dead - morto mobile, target.hidden - nascosto, target.visible - visibile al client (non CheckLOS), target.hp / target.hppercent - caricato HP/percent. Se HP max non è noto, la condizione HP fallisce. Il server può inviare la scala relativa HP del carattere di qualcun altro, quindi hppercent è più conveniente per questo.
- Campi target aggiuntivi: target.notorietà - status 0..7 (0 sconosciuto, 1 Innocente, 2 Alleato, 3 Grigio, 4 Criminale, 5 Nemico, 6 Assassino, 7 Invulnerabile); bersaglio.body — numerico graphic del corpo. Questi non sono vestiti type. Ad esempio target.notoriety != 2 interrompe il tracciamento quando viene perso lo stato di Alleato.
- Una copia delle condizioni viene acquisita quando viene richiamata, comprese le soglie numeriche. La modifica dell'array/variabile di origine non aggiorna la modalità; ripeti Follow con il nuovo array. La modalità annullata non riprende automaticamente quando la condizione non è più soddisfatta.
- Le condizioni vengono controllate sia durante il movimento che quando il personaggio è già vicino al bersaglio. Un elenco regolare di un massimo di 64 elementi viene controllato in un frame di gioco, il controllo successivo non avviene prima di 250 ms. Un elenco più ampio: 64 elementi per fotogramma, quindi una pausa 250 ms. Il campo trascorso potrebbe fermarsi oltre la soglia per la durata del controllo/frame: non è un timer preciso.
- Finché non viene completato il primo controllo dell'intero elenco, non inizia un nuovo percorso. Se la condizione è già soddisfatta, Follow restituirà 1 per la richiesta accettata, quindi si fermerà all'aggiornamento senza il primo passaggio. Potrebbero essere già stati inviati pacchetti di passi del movimento precedente.
- Le nuove condizioni non disabilitano i motivi di stop obbligatori: perdita di bersaglio/giocatore/carta/link, morte del giocatore, cancellazione del proprietario, Terminate tutto e movimento manuale/altro. Il codice dello script non viene eseguito nel thread del gioco; Vengono controllati solo i valori locali elencati.
- Forme di coordinate: Follow(x,y,z,distanza,corsa) e Follow(x,y,z,distanza,corsa,stopConditions). I primi cinque argomenti sono obbligatori. Follow(x,y,z) non è una scorciatoia per le coordinate: i tre argomenti significano comunque target,distanza,corsa.
- In modalità coordinate, la distanza nella condizione indica la distanza X/Y rimanente dal punto, l'altezza è la differenza assoluta dalla sua Z; trascorso e tutti i self.* funzionano come al solito. I campi target.* non sono validi: il punto non ha HP, corpo o stato. Il tentativo di passarli provoca un errore di script finché la vecchia modalità non viene sostituita.
- Le condizioni vengono controllate prima del primo percorso, durante il suo calcolo e mentre il personaggio si muove. L'attivazione di qualsiasi condizione rimuove l'attività e cancella il percorso ad essa appartenente. La frequenza e l'elaborazione di elenchi di grandi dimensioni sono le stesse che seguono un carattere; i passaggi già inviati al server potrebbero essere completati.
- L'attività di coordinate termina quando viene raggiunto il punto oppure la ricerca e il movimento falliscono/terminano senza raggiungerlo. Non vengono attivati ​​tentativi infiniti fino a un punto irraggiungibile. I normali ricalcoli interni di Pathfinder per gli ostacoli vengono mantenuti. Una volta completata, l'abbandono della posizione non riprende l'attività.
- Se Pathfinder ha già inviato gli ultimi passaggi e completato il percorso, ma tali passaggi sono ancora in esecuzione/in attesa di conferma, l'attività continua a verificare le condizioni. La coda dei passaggi inviati in sé non viene cancellata: deve essere elaborata dal normale meccanismo di spostamento e conferma del server.
- La lista può essere assemblata tramite List.Add a DO ... fine del ciclo o FOR e poi passata una volta a checks.ToArray() come ultimo argomento della forma appropriata. Non è necessario richiamare nuovamente Follow ad ogni iterazione: questo sostituisce la modalità e azzera il tempo trascorso. Il numero di righe non è limitato a un numero limitato, ma l'insieme di campi supportati è limitato ai campi elencati sopra.
- After 2000 ms without changing X/Y/Z player mobile-Follow can re-request a path to a stationary target. Il controllo viene eseguito solo quando si verifica la scadenza successiva, al di fuori della ricerca, dopo il rilascio di Player.Steps e della coda Walker e quando è consentito il passaggio successivo. There is no cost to moving at a slow pace and waiting for confirmations; I passaggi inviati non vengono cancellati. La coordinata Follow non lancia tale ripetizione infinita esterna: il ripristino del suo percorso è gestito dal Pathfinder limitato.
- Il Pathfinder generale memorizza fino a 8 divieti direzionali temporanei X/Y/Z per 2000 ms, solo in caso di movimento rifiutato della corrispondente richiesta attiva. Rotazione, sequenza sconosciuta, risincronizzazione e richiesta vecchia/estranea non creano tale divieto. Una nuova richiesta esterna e la perdita del contesto mappa/giocatore li cancella. La ricerca della geometria caricata tenta di aggirare la transizione; non conosce tutti gli ostacoli del server. Senza modificare X/Y/Z del giocatore, sono consentiti fino a 8 ricalcoli interni con una pausa di almeno 40 ms. Non esiste un percorso completo oppure il budget è esaurito: il percorso termina. L'attività coordinata viene quindi completata dopo l'elaborazione dei passaggi inviati; mobile-Follow potrebbe riprovare a causa del ritardo.
- Il controller confronta il numero della propria richiesta di movimento, non il fatto AutoWalking: la fine naturale del percorso non è considerata un comando estraneo. StopOwnedPath trasferisce il numero memorizzato a StopAutoWalkIfRequestGeneration. La nuova richiesta esterna termina la vecchia Follow; fermarlo non cancella il nuovo percorso di qualcun altro.

<a name="uo-follow-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-follow-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-corri-dietro-allultimo-bersaglio-script-diretto"></a>
#### 1. Corri dietro all'ultimo bersaglio: script diretto

**Parametri e flusso di esecuzione:**

- leader — serial dell'ultimo bersaglio. L'unità conferma l'accettazione del regime, non l'arrivo. Dopo la fine del metodo, la modalità continua a funzionare fino all'arresto/perdita del bersaglio.

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2-cammina-per-tre-caselle-e-poi-fermati-funzione-dello-script"></a>
#### 2. Cammina per tre caselle e poi fermati: funzione dello script

**Parametri e flusso di esecuzione:**

- UO.Wait viene misurato in millisecondi. Follow(0) disattiva la modalità follow generale; i successivi movimenti del bersaglio non causano più movimento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3-limita-il-tempo-di-viaggio-e-garantisci-di-disattivarlo---classe-scenario"></a>
#### 3. Limita il tempo di viaggio e garantisci di disattivarlo - classe scenario

**Parametri e flusso di esecuzione:**

- distanza=2, corsa=true; aspettative massime di 20 oltre 500 ms. Exists verifica la presenza di un oggetto, ma non la raggiungibilità del percorso. `finally` interrompe la modalità durante l'uscita/errore normale; La cancellazione di emergenza del proprietario viene inoltre gestita dal cliente.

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
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4-fermati-per-distanza-hp-o-tempo---script-diretto"></a>
#### 4. Fermati per distanza, HP o tempo - script diretto

**Parametri e flusso di esecuzione:**

- Arresto per QUALSIASI condizione: il bersaglio è più lontano di 12 celle O il nostro HP non sono trascorsi più di 40% O 30 secondi. Questo non è AND. StopWhen è fornito per intero, può essere incluso in Include. Uno significa accettazione, non arrivo.

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5-aggiungi-condizioni-tramite-un-elenco-senza-una-dimensione-predefinita---funzione-script"></a>
#### 5. Aggiungi condizioni tramite un elenco senza una dimensione predefinita - funzione script

**Parametri e flusso di esecuzione:**

- Ci fermiamo se il bersaglio è scomparso/morto/non è più alleato, non è rimasta più di 5 resistenza o se la differenza in Z ha superato 16. false significa camminare. ToArray passa un elenco di righe di condizione; la dimensione non è specificata in anticipo. Se il bersaglio non è più un alleato, il movimento non inizierà.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6-seguilo-finché-non-ti-avvicini-quindi-disattiva-completamente-la-modalità---classe-scenario"></a>
#### 6. Seguilo finché non ti avvicini, quindi disattiva completamente la modalità - classe scenario

**Parametri e flusso di esecuzione:**

- Distanza mantenuta 1, condizione di arresto <=3; controllando ogni 250 ms potresti notare un risultato ritardato. Timeout 15000 ms non consente il tracciamento indefinitamente. Restituire Follow significa comunque accettare, non raggiungere i tre quadrati.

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
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7-raccogli-le-condizioni-in-do--fine-del-ciclo-stop-allo-stato-5-o-6---script-diretto"></a>
#### 7. Raccogli le condizioni in DO ... fine del ciclo: stop allo stato 5 o 6 - script diretto

**Parametri e flusso di esecuzione:**

- mentre raccoglie una condizione separata per ciascun elemento status. Fermati allo stato 5 OR 6, possiedi HP <=40% OR dopo 30000 ms. Gli stati vuoti salteranno il ciclo, ma rimarranno le due condizioni successive. Aggiungi nuove righe fino a Follow; una successiva modifica alla Lista non modifica la copia già installata. Per i controlli dei precedenti, non è necessario ripetere il corpo del ciclo.

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8-proprie-espressioni-alla-fine-del-ciclo-until-e-una-fermata-obbligatoria-a-finalmente---funzione-dello-script"></a>
#### 8. Proprie espressioni alla fine del ciclo UNTIL e una fermata obbligatoria a Finalmente - funzione dello script

**Parametri e flusso di esecuzione:**

- StopEscort(leader, startedAt) restituisce bool compatibile 1/0: bersaglio oltre 12 celle O proprio HP <=30 O 30 secondi sono trascorsi. Aggiungi || (un'altra_condizione); Per una combinazione obbligatoria di due controlli, utilizzare (condizioneA && condizioneB). Sconosciuto HP può essere letto come 0; l'esempio quindi si rifiuta di iniziare. Mentre lo script è in esecuzione, controlla le espressioni circa ogni 250 ms; sospendere lo script sospende questi controlli. Infine invia un arresto in caso di uscita/errore normale; La cancellazione del proprietario viene inoltre tracciata dal cliente. Se il target è scomparso e il client si è già fermato Follow, questo ciclo terminerà alle sue condizioni, non oltre il controllo del timeout. Per lavorare dopo la fine del metodo, utilizzare il quarto argomento, come negli esempi precedenti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9-esegui-fino-alla-classe-di-script-x-y-z-esatta"></a>
#### 9. Esegui fino alla classe di script X, Y, Z esatta

**Parametri e flusso di esecuzione:**

- Cinque argomenti: X=1445, Y=1690, Z=0, tolleranza X/Y=0, esegui. Il reso 1 significa accettazione, non arrivo già completato. Una volta lì, l'attività si spegnerà completamente. Per interrompere manualmente in anticipo, chiamare UO.Follow(0).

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
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10-fino-a-un-punto-con-una-fermata-secondo-il-tuo-hp-paralisi-o-tempo---uno-script-diretto"></a>
#### 10. Fino a un punto con una fermata secondo il tuo HP, paralisi o tempo - uno script diretto

**Parametri e flusso di esecuzione:**

- A HP <=40%, paralisi, o dopo 30 secondi, il client interrompe il suo percorso attuale. Altrimenti, l'attività terminerà entro due celle X/Y di (1445,1690), rigorosamente a Z=0. I controlli continuano sia durante la ricerca del percorso che durante lo spostamento; Questo non è un controllo una tantum prima dell'inizio. target.* non si applica qui.

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11-andare-al-dunque-ma-terminare-la-scorta-tre-celle-prima-è-una-funzione-della-sceneggiatura"></a>
#### 11. Andare al dunque, ma terminare la scorta tre celle prima è una funzione della sceneggiatura

**Parametri e flusso di esecuzione:**

- distance=0 nella chiamata specifica un arrivo esatto, ma la condizione distance<=3 termina l'attività prima, quando il controllo successivo rileva tale distanza. false significa camminare. Anche la differenza Z>16 o 20000 ms interrompe l'attività. La direzione non garantisce la percorribilità; sostituire l'offset con il punto del percorso.

<a name="uo-follow-velocità-di-guida-standard"></a>
### Velocità di guida standard

Intervallo minimo di passo: camminare - camminare 400 ms, correre 200 ms; cavalcare - camminare 200 ms, correre 100 ms.

Questi sono limiti client standard, non impostazioni definite automaticamente per il tuo shard. La velocità del server e le modalità di volo vengono conteggiate separatamente. I timer degli script possono rallentare il movimento, ma non riducono questi limiti.

Passi, percorsi, Follow, controlli mouse/tasti e mappa utilizzano la coda condivisa del personaggio. La sostituzione del percorso, la svolta o la regolazione della posizione da parte del server non annulla la pausa rimanente dopo la richiesta del passo. Dopo il ritardo, non vi è alcuna raffica veloce per compensare i fotogrammi persi. L'attesa di conferme, gli ostacoli e la scarsa comunicazione possono rallentare il movimento.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-follow-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-follow-uofollow--uofollow"></a>
#### `UO.Follow()` — `UO.Follow()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget--uofollowany"></a>
#### `UO.Follow(target)` — `UO.Follow(Any)`

**Parametri:** `target` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance--uofollowanyany"></a>
#### `UO.Follow(target, distance)` — `UO.Follow(Any,Any)`

**Parametri:** `target` (Any), `distance` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running--uofollowanyanyany"></a>
#### `UO.Follow(target, distance, running)` — `UO.Follow(Any,Any,Any)`

**Parametri:** `target` (Any), `distance` (Any), `running` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running-stopconditions--uofollowanyanyanyany"></a>
#### `UO.Follow(target, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any)`

**Parametri:** `target` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-F#helper-ffb51c852a49da33).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](IT-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a name="uo-follow-uofollowx-y-z-distance-running--uofollowanyanyanyanyany"></a>
#### `UO.Follow(x, y, z, distance, running)` — `UO.Follow(Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](IT-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a name="uo-follow-uofollowx-y-z-distance-running-stopconditions--uofollowanyanyanyanyanyany"></a>
#### `UO.Follow(x, y, z, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](IT-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](IT-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdir"></a>
## UO.GetDir

[Українська](UO-Topic-movement#uo-getdir) · [Русский](RU-UO-Topic-movement#uo-getdir) · [English](EN-UO-Topic-movement#uo-getdir) · [Deutsch](DE-UO-Topic-movement#uo-getdir) · [Français](FR-UO-Topic-movement#uo-getdir) · [Italiano](IT-UO-Topic-movement#uo-getdir) · [Español](ES-UO-Topic-movement#uo-getdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdir) · [日本語](JA-UO-Topic-movement#uo-getdir) · [한국어](KO-UO-Topic-movement#uo-getdir)

<a name="uo-getdir-firme-c"></a>
### Firme C#

```csharp
int UO.GetDir();
int UO.GetDir(object? id);
```

Legge la direzione del carattere dal modello client.

<a name="uo-getdir-parametri"></a>
### Parametri

- `id` — Oggetto opzionale solo nelle forme a parametro singolo specificate: serial numero/stringa esadecimale, "self", "lasttarget" o nome AddObject. Questo non è graphic/type. Senza discussione si legge il proprio carattere. Prima di leggere un altro oggetto, controlla UO.Exists; un nome sconosciuto non apre l'ambito.

<a name="uo-getdir-valore-restituito"></a>
### Valore restituito

int — direzione mobile senza bit di corsa: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Per sconosciuto, mobile restituisce 0, che significa anche nord.

<a name="uo-getdir-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getdir-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getdir-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(result));
```

<a name="uo-getdir-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La direzione del personaggio viene memorizzata in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(value));
```

<a name="uo-getdir-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La direzione del carattere viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetDir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdir-3-leggi-la-proprietà-delloggetto-selezionato---classe-script"></a>
#### 3. Leggi la proprietà dell'oggetto selezionato - classe script

**Parametri e flusso di esecuzione:**

- Il singolo argomento seleziona l'oggetto lasttarget; il suo serial deve essere noto al cliente. Il grafico/type non viene trasferito qui.
- I dati di un altro oggetto potrebbero essere sconosciuti anche se Exists è positivo. Per le coordinate di un oggetto in una borsa si ottiene la posizione del contenitore e non il punto mondiale.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetDir("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getdir-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getdir-uogetdir--uogetdir"></a>
#### `UO.GetDir()` — `UO.GetDir()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](IT-Runtime-Helpers-F#helper-f980607d06f5862f).
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](IT-Runtime-Helpers-F#helper-fd1142a34d004147): `GetDir("self")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDir() => GetDir("self");
```

<a name="uo-getdir-uogetdirid--uogetdirinteger"></a>
#### `UO.GetDir(id)` — `UO.GetDir(Integer)`

**Parametri:** `id` (Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](IT-Runtime-Helpers-5#helper-524e6476c4489f1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDir(int id) => bridge.GetDir(id);
```

<a name="uo-getdir-uogetdirid--uogetdirstring"></a>
#### `UO.GetDir(id)` — `UO.GetDir(String)`

**Parametri:** `id` (Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](IT-Runtime-Helpers-F#helper-fd1142a34d004147).
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](IT-Runtime-Helpers-5#helper-524e6476c4489f1e): `GetDir(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDir(string id) => GetDir(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdirection"></a>
## UO.GetDirection

[Українська](UO-Topic-movement#uo-getdirection) · [Русский](RU-UO-Topic-movement#uo-getdirection) · [English](EN-UO-Topic-movement#uo-getdirection) · [Deutsch](DE-UO-Topic-movement#uo-getdirection) · [Français](FR-UO-Topic-movement#uo-getdirection) · [Italiano](IT-UO-Topic-movement#uo-getdirection) · [Español](ES-UO-Topic-movement#uo-getdirection) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdirection) · [日本語](JA-UO-Topic-movement#uo-getdirection) · [한국어](KO-UO-Topic-movement#uo-getdirection)

<a name="uo-getdirection-firme-c"></a>
### Firme C#

```csharp
int UO.GetDirection();
dynamic UO.GetDirection(object? objID);
```

Legge la direzione del carattere dal modello client.

<a name="uo-getdirection-parametri"></a>
### Parametri

- `objID` — Oggetto opzionale solo nelle forme a parametro singolo specificate: serial numero/stringa esadecimale, "self", "lasttarget" o nome AddObject. Questo non è graphic/type. Senza discussione si legge il proprio carattere. Prima di leggere un altro oggetto, controlla UO.Exists; un nome sconosciuto non apre l'ambito.

<a name="uo-getdirection-valore-restituito"></a>
### Valore restituito

int — direzione mobile senza bit di corsa: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Per sconosciuto, mobile restituisce 0, che significa anche nord.

<a name="uo-getdirection-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getdirection-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getdirection-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(result));
```

<a name="uo-getdirection-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La direzione del personaggio viene memorizzata in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(value));
```

<a name="uo-getdirection-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La direzione del carattere viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetDirection();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdirection-3-leggi-la-proprietà-delloggetto-selezionato---classe-script"></a>
#### 3. Leggi la proprietà dell'oggetto selezionato - classe script

**Parametri e flusso di esecuzione:**

- Il singolo argomento seleziona l'oggetto lasttarget; il suo serial deve essere noto al cliente. Il grafico/type non viene trasferito qui.
- I dati di un altro oggetto potrebbero essere sconosciuti anche se Exists è positivo. Per le coordinate di un oggetto in una borsa si ottiene la posizione del contenitore e non il punto mondiale.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetDirection("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getdirection-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getdirection-uogetdirection--uogetdirection"></a>
#### `UO.GetDirection()` — `UO.GetDirection()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDirection]`](IT-Runtime-Helpers-E#helper-e83f04da6df95964).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getdirection-uogetdirectionobjid--uogetdirectionany"></a>
#### `UO.GetDirection(objID)` — `UO.GetDirection(Any)`

**Parametri:** `objID` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-D#helper-d349da02eec52ab6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getdirection": return new InjectionValue(bridge.GetDir(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpatharray"></a>
## UO.GetPathArray

[Українська](UO-Topic-movement#uo-getpatharray) · [Русский](RU-UO-Topic-movement#uo-getpatharray) · [English](EN-UO-Topic-movement#uo-getpatharray) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray) · [Français](FR-UO-Topic-movement#uo-getpatharray) · [Italiano](IT-UO-Topic-movement#uo-getpatharray) · [Español](ES-UO-Topic-movement#uo-getpatharray) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray) · [日本語](JA-UO-Topic-movement#uo-getpatharray) · [한국어](KO-UO-Topic-movement#uo-getpatharray)

<a name="uo-getpatharray-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetPathArray(object? xdst, object? ydst, object? optimized, object? accuracy);
```

Restituisce il percorso dalla posizione attuale del personaggio a X/Y senza eseguire alcuna mossa.

<a name="uo-getpatharray-parametri"></a>
### Parametri

- `xdst` — Coordinata mondiale X della destinazione, 0..65535. Questo non è serial o una posizione all'interno di un gump.
- `ydst` - Coordinata Y mondiale della destinazione, 0..65535.
- `optimized` - true consente transizioni diagonali; false lascia quattro direzioni diritte in questa forma compatibile. Questo è diverso dal significato ottimizzato di MoveXY.
- `accuracy` — Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in essa. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y precisi.

<a name="uo-getpatharray-valore-restituito"></a>
### Valore restituito

Matrice di record `[x,y,z]`, ogni campo è un int. `[0]` dell'array esterno è il punto iniziale; l'ultima voce rientra nella tolleranza target specificata. Il numero di passaggi è ArrayLength(percorso)-1 solo per un array non vuoto. Un array vuoto `[]` significa che non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il numero di passaggi è 0. Il percorso parziale non viene restituito.

<a name="uo-getpatharray-comportamento"></a>
### Comportamento

- La squadra calcola solo il percorso; non avvia il movimento né apre le porte. Per eseguire, utilizzare NewMoveXY/MoveXYZ e controllare il proprio risultato.
- La ricerca evita gli ostacoli considerando che le mosse adiacenti hanno lo stesso costo; su una mappa costante si cerca il percorso con il minor numero di passi. Viene controllata l’effettiva pervietà di ciascuna costola, compresa l’altezza e i limiti delle diagonali del cliente.
- UO.LimitMove controlla la distanza: 2000 per impostazione iniziale, zero senza limite. Non esistono limiti nascosti di 4096 passi/nodi o 10000 nodi. Il lavoro procede in sezioni interrompibili. GetPathArray rispetta la soglia di stamina moveThroughNPC e moveOpenDoor.
- Nel client, il calcolo è suddiviso in porzioni fino a 32 nodi con un controllo del budget di circa 1 ms tra i nodi. L'annullamento viene controllato tra una porzione e l'altra. La lettura della carta rimane nel thread del gioco; non è una promessa di un tempo di lettura fisso del singolo disco.
- La mappa può cambiare dopo la verifica: i personaggi si muovono, le porte si chiudono, il server corregge la situazione. L'array risultante è un piano per i dati locali disponibili, non una conferma del server.
- SetBadLocation esclude le celle, SetBadObject esclude le aree attorno a oggetti del mondo caricati idonei. Viene utilizzata un'istantanea degli elenchi di runtime al momento della richiesta; i divieti di un altro lancio non vengono ereditati. La validità della cella iniziale non viene controllata: è specificata dal codice chiamante. Non è possibile utilizzare una Z arbitraria all'interno di un muro come posizione iniziale valida.
- Mappa e X/Y/Z iniziali provengono dal personaggio; tolleranza Z: 255. moveThroughNPC imposta la soglia di stamina, moveOpenDoor permette il percorso attraverso le porte. GetPathArray non apre porte e non muove il personaggio.

<a name="uo-getpatharray-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getpatharray-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray-1-scopri-il-numero-di-passaggi-script-diretto"></a>
#### 1. Scopri il numero di passaggi: script diretto

**Parametri e flusso di esecuzione:**

- Xdst: cinque celle a est; Ydst ex; Ottimizzato=true; Precisione=0.
- il conteggio include il punto di partenza. La sottrazione 1 viene eseguita solo dopo aver verificato la presenza di un array non vuoto.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray-2-enumerare-le-coordinate-del-percorso---funzione-dello-script"></a>
#### 2. Enumerare le coordinate del percorso - funzione dello script

**Parametri e flusso di esecuzione:**

- Obiettivo 1445/1690; Ottimizzato=false esclude le diagonali; Precisione=1 risolve la cella più vicina nel quadrato di tolleranza.
- punto[0]/[1]/[2] - X/Y/Z. Non è graphic, serial o di tipo superficiale.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray-3-controlla-il-percorso-prima-del-comando-di-spostamento-individuale---classe-di-script"></a>
#### 3. Controlla il percorso prima del comando di spostamento individuale - Classe di script

**Parametri e flusso di esecuzione:**

- La prima squadra conta solo il percorso. Il secondo controlla/esegue nuovamente il movimento, callback=0, timeout=5000.
- Se devi solo andare, il preliminare GetPathArray è facoltativo e aggiunge lavoro.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpatharray-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getpatharray-uogetpatharrayxdst-ydst-optimized-accuracy--uogetpatharrayanyanyanyany"></a>
#### `UO.GetPathArray(xdst, ydst, optimized, accuracy)` — `UO.GetPathArray(Any,Any,Any,Any)`

**Parametri:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-084436625bc54921).
- Mappa e X/Y/Z iniziali provengono dal personaggio; tolleranza Z: 255. moveThroughNPC imposta la soglia di stamina, moveOpenDoor permette il percorso attraverso le porte. GetPathArray non apre porte e non muove il personaggio.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](IT-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getpatharray":

                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),

                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpatharray3d"></a>
## UO.GetPathArray3D

[Українська](UO-Topic-movement#uo-getpatharray3d) · [Русский](RU-UO-Topic-movement#uo-getpatharray3d) · [English](EN-UO-Topic-movement#uo-getpatharray3d) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray3d) · [Français](FR-UO-Topic-movement#uo-getpatharray3d) · [Italiano](IT-UO-Topic-movement#uo-getpatharray3d) · [Español](ES-UO-Topic-movement#uo-getpatharray3d) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray3d) · [日本語](JA-UO-Topic-movement#uo-getpatharray3d) · [한국어](KO-UO-Topic-movement#uo-getpatharray3d)

<a name="uo-getpatharray3d-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics, object? allowDoors);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics, object? allowDoors, object? allowDiagonal);
```

Calcola una matrice del percorso completo tra due punti nel mondo con controllo dell'altezza e filtri aggiuntivi.

<a name="uo-getpatharray3d-parametri"></a>
### Parametri

- `startX` - Mondo iniziale X, 0..65535.
- `startY` - Mondo iniziale Y, 0..65535.
- `startZ` — Altezza iniziale -128..127.
- `finishX` — Obiettivo del mondo X, 0..65535.
- `finishY` — Obiettivo del mondo Y, 0..65535.
- `finishZ` — Altezza target -128..127.
- `map` — Numero della carta attualmente caricata, ad esempio UO.WorldNum(). L'altra mappa fornisce un array vuoto che include la corrispondenza X/Y/Z.
- `accuracyXY` — Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in essa. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y precisi.
- `accuracyZ` — Tolleranza altezza: abs (Z effettiva - Z richiesta), limitata da 0..255. Lo zero richiede un'altitudine precisa; 255 disabilita virtualmente il limite Z.
- `run` - Flag di esecuzione compatibile richiesto. La richiesta non sposta nulla; in questo formato, Ottimizzato è sempre true, quindi l'esecuzione non modifica la sequenza di celle o il numero di passaggi.
- UO.LimitMove controlla la distanza: 2000 per impostazione iniziale, zero senza limite. Non esistono limiti nascosti di 4096 passi/nodi o 10000 nodi. Il lavoro procede in sezioni interrompibili. GetPathArray rispetta la soglia di stamina moveThroughNPC e moveOpenDoor.
- `maxSteps` — Numero facoltativo di archi del percorso, escluso il punto iniziale. maxSteps > 0 imposta un limite; zero, negativo o assente significa nessun limite al numero di passi. UO.LimitMove controlla separatamente la distanza dalla destinazione.
- `maxDistance` — Limite opzionale sulla distanza iniziale max(abs(dx),abs(dy)) dal bersaglio. 0/absence lo disabilita. Questa non è la deviazione consentita durante l'attraversamento e non la lunghezza del percorso trovato.
- `avoidMobiles` - true esclude i caratteri caricati X/Y, eccetto self, tramite snapshot all'inizio della chiamata; L'altezza di questo filtro non viene presa in considerazione. L'impostazione predefinita è false. Si applica ancora il normale controllo di autorizzazione del cliente.
- `avoidStatics` - true esclude una cella con qualsiasi ingresso statico, anche attraversabile o ad altezza diversa. L'impostazione predefinita è false. Si tratta di un filtro rigoroso e non solo di un divieto di muri invalicabili.
- `allowDoors` - true consente un tentativo di percorso attraverso una tessera porta trovata, anche se la porta chiusa fallisce il normale controllo. L'impostazione predefinita è false. La porta non si apre; accesso, Z e permeabilità dovranno essere ricontrollati in fase di esecuzione.
- `allowDiagonal` - true/assente consente otto direzioni con controllo dell'angolo; false - solo quattro direzioni in avanti.

<a name="uo-getpatharray3d-valore-restituito"></a>
### Valore restituito

Matrice di record `[x,y,z]`, ogni campo è un int. `[0]` dell'array esterno è il punto iniziale; l'ultima voce rientra nella tolleranza target specificata. Il numero di passaggi è ArrayLength(percorso)-1 solo per un array non vuoto. Un array vuoto `[]` significa che non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il numero di passaggi è 0. Il percorso parziale non viene restituito.

<a name="uo-getpatharray3d-comportamento"></a>
### Comportamento

- La squadra calcola solo il percorso; non avvia il movimento né apre le porte. Per eseguire, utilizzare NewMoveXY/MoveXYZ e controllare il proprio risultato.
- La ricerca evita gli ostacoli considerando che le mosse adiacenti hanno lo stesso costo; su una mappa costante si cerca il percorso con il minor numero di passi. Viene controllata l’effettiva pervietà di ciascuna costola, compresa l’altezza e i limiti delle diagonali del cliente.
- UO.LimitMove controlla la distanza: 2000 per impostazione iniziale, zero senza limite. Non esistono limiti nascosti di 4096 passi/nodi o 10000 nodi. Il lavoro procede in sezioni interrompibili. GetPathArray rispetta la soglia di stamina moveThroughNPC e moveOpenDoor.
- Nel client, il calcolo è suddiviso in porzioni fino a 32 nodi con un controllo del budget di circa 1 ms tra i nodi. L'annullamento viene controllato tra una porzione e l'altra. La lettura della carta rimane nel thread del gioco; non è una promessa di un tempo di lettura fisso del singolo disco.
- La mappa può cambiare dopo la verifica: i personaggi si muovono, le porte si chiudono, il server corregge la situazione. L'array risultante è un piano per i dati locali disponibili, non una conferma del server.
- SetBadLocation esclude le celle, SetBadObject esclude le aree attorno a oggetti del mondo caricati idonei. Viene utilizzata un'istantanea degli elenchi di runtime al momento della richiesta; i divieti di un altro lancio non vengono ereditati. La validità della cella iniziale non viene controllata: è specificata dal codice chiamante. Non è possibile utilizzare una Z arbitraria all'interno di un muro come posizione iniziale valida.

<a name="uo-getpatharray3d-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getpatharray3d-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 4, UO.GetY(), UO.GetZ(), UO.WorldNum(), 0, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray3d-1-percorso-alla-stessa-altezza-con-tolleranza-precisa---scrittura-diretta"></a>
#### 1. Percorso alla stessa altezza con tolleranza precisa - scrittura diretta

**Parametri e flusso di esecuzione:**

- I primi tre valori sono gli originali X/Y/Z; i prossimi tre sono lo scopo.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 richiedono una posizione precisa. run=false non attiva la camminata.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray3d-2-tutti-i-parametri-con-filtri-sono-una-funzione-di-script"></a>
#### 2. Tutti i parametri con filtri sono una funzione di script

**Parametri e flusso di esecuzione:**

- Obiettivo 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true rimane un flag di compatibilità.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. L'array potrebbe essere vuoto.
- L'altezza delle porte è un presupposto di pianificazione; non vi è alcuna garanzia di apertura e passaggio.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getpatharray3d-3-leggi-lultimo-punto-raggiunto---classe-di-script"></a>
#### 3. Leggi l'ultimo punto raggiunto - Classe di script

**Parametri e flusso di esecuzione:**

- accuracyXY=2/accuracyZ=5 risolve il punto adatto più vicino; maxSteps=100.
- last è l'ultima voce nel piano, non la posizione attuale del personaggio. La squadra non lo sposta.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpatharray3d-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run--uogetpatharray3danyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any)

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](IT-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](IT-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps--uogetpatharray3danyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any)

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](IT-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](IT-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any)

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](IT-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](IT-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any)

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](IT-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](IT-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any)

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](IT-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](IT-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics, allowDoors)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any), `allowDoors` (Any)

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](IT-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](IT-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors-allowdiagonal--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics, allowDoors, allowDiagonal)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any), `allowDoors` (Any), `allowDiagonal` (Any)

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](IT-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](IT-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getrun"></a>
## UO.GetRun

[Українська](UO-Topic-movement#uo-getrun) · [Русский](RU-UO-Topic-movement#uo-getrun) · [English](EN-UO-Topic-movement#uo-getrun) · [Deutsch](DE-UO-Topic-movement#uo-getrun) · [Français](FR-UO-Topic-movement#uo-getrun) · [Italiano](IT-UO-Topic-movement#uo-getrun) · [Español](ES-UO-Topic-movement#uo-getrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrun) · [日本語](JA-UO-Topic-movement#uo-getrun) · [한국어](KO-UO-Topic-movement#uo-getrun)

<a name="uo-getrun-firme-c"></a>
### Firme C#

```csharp
int UO.GetRun();
int UO.GetRun(object? id);
```

Controlla la bandiera in esecuzione nell'ultima direzione nota mobile.

<a name="uo-getrun-parametri"></a>
### Parametri

- `id` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o il nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. GetRun ha anche la forma GetRun() per self.

<a name="uo-getrun-valore-restituito"></a>
### Valore restituito

int 1 - caricato mobile ha l'attributo Direction.Running. int 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o eliminato. L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self usa anche Moving().

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-getrun-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self usa anche Moving().

<a name="uo-getrun-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getrun-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetRun("self");
UO.Print("GetRun: " + Convert.ToString(result));
```

<a name="uo-getrun-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- L'argomento self seleziona esplicitamente il suo carattere. stato - solo 1/0.
- L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self usa anche Moving().

```csharp
var state = UO.GetRun("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-getrun-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- IsNpc esclude soggetto e oggetto sconosciuto. target memorizza un singolo serial anziché un riferimento live a un lasttarget mutevole.
- Il risultato si riferisce al campo Direction.Running. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetRun(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getrun-3-confronta-lo-stato-prima-e-dopo-la-pausa-classe-di-script"></a>
#### 3. Confronta lo stato prima e dopo la pausa: classe di script

**Parametri e flusso di esecuzione:**

- UO.Wait(500): pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
- Vengono confrontate due immagini. Le modifiche intermedie potrebbero non essere perse e questa non è una sottoscrizione continua agli eventi del server.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetRun(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetRun(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getrun-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getrun-uogetrun--uogetrun"></a>
#### `UO.GetRun()` — `UO.GetRun()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetRun`](IT-Runtime-Helpers-7#helper-7a1dc780695f5b7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](IT-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```

<a name="uo-getrun-uogetrunid--uogetrunany"></a>
#### `UO.GetRun(id)` — `UO.GetRun(Any)`

**Parametri:** `id` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetRun`](IT-Runtime-Helpers-B#helper-b08929da7711b8ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](IT-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getrunmounttimer"></a>
## UO.GetRunMountTimer

[Українська](UO-Topic-movement#uo-getrunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrunmounttimer) · [English](EN-UO-Topic-movement#uo-getrunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrunmounttimer) · [Français](FR-UO-Topic-movement#uo-getrunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrunmounttimer) · [Español](ES-UO-Topic-movement#uo-getrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrunmounttimer)

<a name="uo-getrunmounttimer-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetRunMountTimer();
```

Mostra l'intervallo configurato di un passo di corsa del cavallo in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.

<a name="uo-getrunmounttimer-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getrunmounttimer-valore-restituito"></a>
### Valore restituito

int da 100 a 2000 compreso - intervallo configurato in millisecondi. L'impostazione predefinita è 100. Questo è il numero di volte, non true/false, non ID e non il numero di celle passate.

<a name="uo-getrunmounttimer-comportamento"></a>
### Comportamento

- L'impostazione si applica alla modalità di guida. Il valore standard e minimo consentito è 100 ms; il limite superiore è 2000 ms. Le altre tre modalità hanno impostazioni separate.
- Questo è l'intervallo di movimento locale del personaggio, non il ping, FPS, il timeout di ricerca del percorso o la durata misurata del passaggio del server. Aumentando il numero si rallenta il movimento; la diminuzione al di sotto dell'intervallo standard non accelera l'invio dei pacchetti.
- La squadra stessa non inizia a muoversi, non monta sulla cavalcatura e non cambia la modalità camminata/corsa. La modalità viene selezionata durante la guida; anche la modalità di velocità e il volo specificati dal server vengono presi in considerazione dal client.
- L'impostazione è generale per il movimento di questo client: può essere utilizzata dal controllo manuale, dal percorso della mappa e da altri script. Modificandolo temporaneamente, mantiene il valore precedente e lo ripristina dopo l'operazione; non modificare una modalità contemporaneamente da diverse procedure.
- I passi di svolta e deviazione sono diversi dai movimenti normali. La conferma del server, i ritardi di comunicazione e gli ostacoli possono aumentare il tempo effettivo. Il client non invia una serie di passaggi accelerati per recuperare i frame mancanti.

<a name="uo-getrunmounttimer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getrunmounttimer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetRunMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrunmounttimer-1-controlla-lintervallo-corrente---script-diretto"></a>
#### 1. Controlla l'intervallo corrente - script diretto

**Parametri e flusso di esecuzione:**

- UO.GetRunMountTimer() viene chiamato senza argomenti. delayMs — intervallo di corsa a cavallo; le altre modalità non vengono misurate qui.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrunmounttimer-2-stimare-il-contributo-dei-ritardi-su-un-percorso-breve---funzione-scenario"></a>
#### 2. Stimare il contributo dei ritardi su un percorso breve - funzione scenario

**Parametri e flusso di esecuzione:**

- passi=5 è il numero di passi da valutare, non un parametro di comando. La moltiplicazione dà solo il contributo dei ritardi configurati; non è una promessa dell'orario di arrivo o un timeout del percorso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetRunMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getrunmounttimer-3-rimuovi-il-rallentamento-aggiunto-in-precedenza-la-classe-di-script"></a>
#### 3. Rimuovi il rallentamento aggiunto in precedenza: la classe di script

**Parametri e flusso di esecuzione:**

- precedente viene confrontato con 100 ms. Viene impostato l'intervallo standard, le altre tre modalità vengono salvate. Il personaggio non si sposta da nessuna parte dalla sfida stessa.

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
        var previous = UO.GetRunMountTimer();
        if (Truth(previous > 100))
        {
            UO.SetRunMountTimer(100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getrunmounttimer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getrunmounttimer-uogetrunmounttimer--uogetrunmounttimer"></a>
#### `UO.GetRunMountTimer()` — `UO.GetRunMountTimer()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-3#helper-30b91a6684eafd46).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getrunmounttimer": return new InjectionValue(state.RunMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getrununmounttimer"></a>
## UO.GetRunUnMountTimer

[Українська](UO-Topic-movement#uo-getrununmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrununmounttimer) · [English](EN-UO-Topic-movement#uo-getrununmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrununmounttimer) · [Français](FR-UO-Topic-movement#uo-getrununmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrununmounttimer) · [Español](ES-UO-Topic-movement#uo-getrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrununmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrununmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrununmounttimer)

<a name="uo-getrununmounttimer-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetRunUnMountTimer();
```

Mostra l'intervallo configurato di un passo di camminata in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.

<a name="uo-getrununmounttimer-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getrununmounttimer-valore-restituito"></a>
### Valore restituito

int da 200 a 2000 compreso - intervallo configurato in millisecondi. L'impostazione predefinita è 200. Questo è il numero di volte, non true/false, non ID e non il numero di celle passate.

<a name="uo-getrununmounttimer-comportamento"></a>
### Comportamento

- L'impostazione si applica alla modalità camminata. Il valore standard e minimo consentito è 200 ms; il limite superiore è 2000 ms. Le altre tre modalità hanno impostazioni separate.
- Questo è l'intervallo di movimento locale del personaggio, non il ping, FPS, il timeout di ricerca del percorso o la durata misurata del passaggio del server. Aumentando il numero si rallenta il movimento; la diminuzione al di sotto dell'intervallo standard non accelera l'invio dei pacchetti.
- La squadra stessa non inizia a muoversi, non monta sulla cavalcatura e non cambia la modalità camminata/corsa. La modalità viene selezionata durante la guida; anche la modalità di velocità e il volo specificati dal server vengono presi in considerazione dal client.
- L'impostazione è generale per il movimento di questo client: può essere utilizzata dal controllo manuale, dal percorso della mappa e da altri script. Modificandolo temporaneamente, mantiene il valore precedente e lo ripristina dopo l'operazione; non modificare una modalità contemporaneamente da diverse procedure.
- I passi di svolta e deviazione sono diversi dai movimenti normali. La conferma del server, i ritardi di comunicazione e gli ostacoli possono aumentare il tempo effettivo. Il client non invia una serie di passaggi accelerati per recuperare i frame mancanti.

<a name="uo-getrununmounttimer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getrununmounttimer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetRunUnMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrununmounttimer-1-controlla-lintervallo-corrente---script-diretto"></a>
#### 1. Controlla l'intervallo corrente - script diretto

**Parametri e flusso di esecuzione:**

- UO.GetRunUnmountTimer() viene chiamato senza argomenti. delayMs - intervallo di corsa a piedi; le altre modalità non vengono misurate qui.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrununmounttimer-2-stimare-il-contributo-dei-ritardi-su-un-percorso-breve---funzione-scenario"></a>
#### 2. Stimare il contributo dei ritardi su un percorso breve - funzione scenario

**Parametri e flusso di esecuzione:**

- passi=5 è il numero di passi da valutare, non un parametro di comando. La moltiplicazione dà solo il contributo dei ritardi configurati; non è una promessa dell'orario di arrivo o un timeout del percorso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetRunUnMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getrununmounttimer-3-rimuovi-il-rallentamento-aggiunto-in-precedenza-la-classe-di-script"></a>
#### 3. Rimuovi il rallentamento aggiunto in precedenza: la classe di script

**Parametri e flusso di esecuzione:**

- precedente viene confrontato con 200 ms. Viene impostato l'intervallo standard, le altre tre modalità vengono salvate. Il personaggio non si sposta da nessuna parte dalla sfida stessa.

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
        var previous = UO.GetRunUnMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetRunUnmountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getrununmounttimer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getrununmounttimer-uogetrununmounttimer--uogetrununmounttimer"></a>
#### `UO.GetRunUnMountTimer()` — `UO.GetRunUnMountTimer()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-D#helper-d1ff5c2d53324701).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getrununmounttimer": return new InjectionValue(state.RunUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getwalkmounttimer"></a>
## UO.GetWalkMountTimer

[Українська](UO-Topic-movement#uo-getwalkmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkmounttimer)

<a name="uo-getwalkmounttimer-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetWalkMountTimer();
```

Mostra l'intervallo configurato di un passo della camminata a cavallo in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.

<a name="uo-getwalkmounttimer-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getwalkmounttimer-valore-restituito"></a>
### Valore restituito

int da 200 a 2000 compreso - intervallo configurato in millisecondi. L'impostazione predefinita è 200. Questo è il numero di volte, non true/false, non ID e non il numero di celle passate.

<a name="uo-getwalkmounttimer-comportamento"></a>
### Comportamento

- L'impostazione si applica alla modalità di guida. Il valore standard e minimo consentito è 200 ms; il limite superiore è 2000 ms. Le altre tre modalità hanno impostazioni separate.
- Questo è l'intervallo di movimento locale del personaggio, non il ping, FPS, il timeout di ricerca del percorso o la durata misurata del passaggio del server. Aumentando il numero si rallenta il movimento; la diminuzione al di sotto dell'intervallo standard non accelera l'invio dei pacchetti.
- La squadra stessa non inizia a muoversi, non monta sulla cavalcatura e non cambia la modalità camminata/corsa. La modalità viene selezionata durante la guida; anche la modalità di velocità e il volo specificati dal server vengono presi in considerazione dal client.
- L'impostazione è generale per il movimento di questo client: può essere utilizzata dal controllo manuale, dal percorso della mappa e da altri script. Modificandolo temporaneamente, mantiene il valore precedente e lo ripristina dopo l'operazione; non modificare una modalità contemporaneamente da diverse procedure.
- I passi di svolta e deviazione sono diversi dai movimenti normali. La conferma del server, i ritardi di comunicazione e gli ostacoli possono aumentare il tempo effettivo. Il client non invia una serie di passaggi accelerati per recuperare i frame mancanti.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-getwalkmounttimer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getwalkmounttimer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkmounttimer-1-controlla-lintervallo-corrente---script-diretto"></a>
#### 1. Controlla l'intervallo corrente - script diretto

**Parametri e flusso di esecuzione:**

- UO.GetWalkMountTimer() viene chiamato senza argomenti. delayMs — intervallo di camminata a cavallo; le altre modalità non vengono misurate qui.

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkmounttimer-2-stimare-il-contributo-dei-ritardi-su-un-percorso-breve---funzione-scenario"></a>
#### 2. Stimare il contributo dei ritardi su un percorso breve - funzione scenario

**Parametri e flusso di esecuzione:**

- passi=5 è il numero di passi da valutare, non un parametro di comando. La moltiplicazione dà solo il contributo dei ritardi configurati; non è una promessa dell'orario di arrivo o un timeout del percorso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getwalkmounttimer-3-rimuovi-il-rallentamento-aggiunto-in-precedenza-la-classe-di-script"></a>
#### 3. Rimuovi il rallentamento aggiunto in precedenza: la classe di script

**Parametri e flusso di esecuzione:**

- precedente viene confrontato con 200 ms. Viene impostato l'intervallo standard, le altre tre modalità vengono salvate. Il personaggio non si sposta da nessuna parte dalla sfida stessa.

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
        var previous = UO.GetWalkMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetWalkMountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getwalkmounttimer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
#### `UO.GetWalkMountTimer()` — `UO.GetWalkMountTimer()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-9#helper-94b3a30973f11448).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getwalkmounttimer": return new InjectionValue(state.WalkMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getwalkunmounttimer"></a>
## UO.GetWalkUnmountTimer

[Українська](UO-Topic-movement#uo-getwalkunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkunmounttimer)

<a name="uo-getwalkunmounttimer-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Mostra l'intervallo configurato di un passo di camminata in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.

<a name="uo-getwalkunmounttimer-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getwalkunmounttimer-valore-restituito"></a>
### Valore restituito

int da 400 a 2000 compreso - intervallo configurato in millisecondi. L'impostazione predefinita è 400. Questo è il numero di volte, non true/false, non ID e non il numero di celle passate.

<a name="uo-getwalkunmounttimer-comportamento"></a>
### Comportamento

- L'impostazione si applica alla modalità camminata. Il valore standard e minimo consentito è 400 ms; il limite superiore è 2000 ms. Le altre tre modalità hanno impostazioni separate.
- Questo è l'intervallo di movimento locale del personaggio, non il ping, FPS, il timeout di ricerca del percorso o la durata misurata del passaggio del server. Aumentando il numero si rallenta il movimento; la diminuzione al di sotto dell'intervallo standard non accelera l'invio dei pacchetti.
- La squadra stessa non inizia a muoversi, non monta sulla cavalcatura e non cambia la modalità camminata/corsa. La modalità viene selezionata durante la guida; anche la modalità di velocità e il volo specificati dal server vengono presi in considerazione dal client.
- L'impostazione è generale per il movimento di questo client: può essere utilizzata dal controllo manuale, dal percorso della mappa e da altri script. Modificandolo temporaneamente, mantiene il valore precedente e lo ripristina dopo l'operazione; non modificare una modalità contemporaneamente da diverse procedure.
- I passi di svolta e deviazione sono diversi dai movimenti normali. La conferma del server, i ritardi di comunicazione e gli ostacoli possono aumentare il tempo effettivo. Il client non invia una serie di passaggi accelerati per recuperare i frame mancanti.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-getwalkunmounttimer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getwalkunmounttimer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkunmounttimer-1-controlla-lintervallo-corrente---script-diretto"></a>
#### 1. Controlla l'intervallo corrente - script diretto

**Parametri e flusso di esecuzione:**

- UO.GetWalkUnmountTimer() viene chiamato senza argomenti. delayMs — intervallo di camminata; le altre modalità non vengono misurate qui.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkunmounttimer-2-stimare-il-contributo-dei-ritardi-su-un-percorso-breve---funzione-scenario"></a>
#### 2. Stimare il contributo dei ritardi su un percorso breve - funzione scenario

**Parametri e flusso di esecuzione:**

- passi=5 è il numero di passi da valutare, non un parametro di comando. La moltiplicazione dà solo il contributo dei ritardi configurati; non è una promessa dell'orario di arrivo o un timeout del percorso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getwalkunmounttimer-3-rimuovi-il-rallentamento-aggiunto-in-precedenza-la-classe-di-script"></a>
#### 3. Rimuovi il rallentamento aggiunto in precedenza: la classe di script

**Parametri e flusso di esecuzione:**

- precedente viene confrontato con 400 ms. Viene impostato l'intervallo standard, le altre tre modalità vengono salvate. Il personaggio non si sposta da nessuna parte dalla sfida stessa.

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
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getwalkunmounttimer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
#### `UO.GetWalkUnmountTimer()` — `UO.GetWalkUnmountTimer()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-8#helper-8a6f53c3b388b9ba).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getwalkunmounttimer": return new InjectionValue(state.WalkUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ismoving"></a>
## UO.IsMoving

[Українська](UO-Topic-movement#uo-ismoving) · [Русский](RU-UO-Topic-movement#uo-ismoving) · [English](EN-UO-Topic-movement#uo-ismoving) · [Deutsch](DE-UO-Topic-movement#uo-ismoving) · [Français](FR-UO-Topic-movement#uo-ismoving) · [Italiano](IT-UO-Topic-movement#uo-ismoving) · [Español](ES-UO-Topic-movement#uo-ismoving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-ismoving) · [日本語](JA-UO-Topic-movement#uo-ismoving) · [한국어](KO-UO-Topic-movement#uo-ismoving)

<a name="uo-ismoving-firme-c"></a>
### Firme C#

```csharp
int UO.IsMoving();
```

Controlla il movimento del tuo personaggio.

<a name="uo-ismoving-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-ismoving-valore-restituito"></a>
### Valore restituito

int bool (1/0): 1 - Pathfinder automatico è attivo o ci sono ancora passaggi nella coda del personaggio; 0 - mancano entrambi oppure il personaggio non è caricato. Questa non è una conferma del raggiungimento di un obiettivo o del numero di passaggi.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-ismoving-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-ismoving-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-ismoving-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.IsMoving();
UO.Print("IsMoving: " + Convert.ToString(result));
```

<a name="uo-ismoving-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo — numero 1 o 0; Il testo del messaggio serve come esempio di elaborazione del ramo.
- 1 - il Pathfinder automatico è attivo o ci sono ancora dei passaggi nella coda del personaggio; 0 - mancano entrambi o il personaggio non è caricato. Questa non è una conferma del raggiungimento di un obiettivo o del numero di passaggi.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismoving-2-il-controllo-della-presenza-di-un-personaggio-è-una-funzione-della-sceneggiatura"></a>
#### 2. Il controllo della presenza di un personaggio è una funzione della sceneggiatura

**Parametri e flusso di esecuzione:**

- Il comando non ha argomenti oggetto: anche dopo Exists(self), legge solo il proprio stato.
- Exists(self) controlla il carico del giocatore separatamente dal flag richiesto. Il mondo può cambiare tra un controllo e l'altro.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismoving-3-nota-il-cambiamento-di-stato-senza-attendere-indefinitamente-classe-di-script"></a>
#### 3. Nota il cambiamento di stato senza attendere indefinitamente: classe di script

**Parametri e flusso di esecuzione:**

- Le due chiamate senza argomenti leggono self; UO.Wait(500) - pausa per mezzo secondo.
- Vengono confrontate due istantanee di flag. Le transizioni tra le inquadrature possono essere saltate; non è un abbonamento a tutti gli eventi del server.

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ismoving-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-ismoving-uoismoving--uoismoving"></a>
#### `UO.IsMoving()` — `UO.IsMoving()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMoving`](IT-Runtime-Helpers-3#helper-3926f7f50155d8c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](IT-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isrunning"></a>
## UO.IsRunning

[Українська](UO-Topic-movement#uo-isrunning) · [Русский](RU-UO-Topic-movement#uo-isrunning) · [English](EN-UO-Topic-movement#uo-isrunning) · [Deutsch](DE-UO-Topic-movement#uo-isrunning) · [Français](FR-UO-Topic-movement#uo-isrunning) · [Italiano](IT-UO-Topic-movement#uo-isrunning) · [Español](ES-UO-Topic-movement#uo-isrunning) · [繁體中文](ZH-TW-UO-Topic-movement#uo-isrunning) · [日本語](JA-UO-Topic-movement#uo-isrunning) · [한국어](KO-UO-Topic-movement#uo-isrunning)

<a name="uo-isrunning-firme-c"></a>
### Firme C#

```csharp
int UO.IsRunning(object? objID);
```

Controlla la bandiera in esecuzione nell'ultima direzione nota mobile.

<a name="uo-isrunning-parametri"></a>
### Parametri

- `objID` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. L'argomento è obbligatorio; per te, supera self.

<a name="uo-isrunning-valore-restituito"></a>
### Valore restituito

int 1 - caricato mobile ha l'attributo Direction.Running. int 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o eliminato. L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self usa anche Moving().

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-isrunning-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self usa anche Moving().

<a name="uo-isrunning-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-isrunning-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="uo-isrunning-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- L'argomento self seleziona esplicitamente il suo carattere. stato - solo 1/0.
- L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self usa anche Moving().

```csharp
var state = UO.IsRunning("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-isrunning-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- IsNpc esclude soggetto e oggetto sconosciuto. target memorizza un singolo serial anziché un riferimento live a un lasttarget mutevole.
- Il risultato si riferisce al campo Direction.Running. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsRunning(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isrunning-3-confronta-lo-stato-prima-e-dopo-la-pausa-classe-di-script"></a>
#### 3. Confronta lo stato prima e dopo la pausa: classe di script

**Parametri e flusso di esecuzione:**

- UO.Wait(500): pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
- Vengono confrontate due immagini. Le modifiche intermedie potrebbero non essere perse e questa non è una sottoscrizione continua agli eventi del server.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsRunning(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsRunning(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isrunning-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
#### `UO.IsRunning(objID)` — `UO.IsRunning(Any)`

**Parametri:** `objID` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-5e617299a76d225d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](IT-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-laststepquseddoor"></a>
## UO.LastStepQUsedDoor

[Українська](UO-Topic-movement#uo-laststepquseddoor) · [Русский](RU-UO-Topic-movement#uo-laststepquseddoor) · [English](EN-UO-Topic-movement#uo-laststepquseddoor) · [Deutsch](DE-UO-Topic-movement#uo-laststepquseddoor) · [Français](FR-UO-Topic-movement#uo-laststepquseddoor) · [Italiano](IT-UO-Topic-movement#uo-laststepquseddoor) · [Español](ES-UO-Topic-movement#uo-laststepquseddoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-laststepquseddoor) · [日本語](JA-UO-Topic-movement#uo-laststepquseddoor) · [한국어](KO-UO-Topic-movement#uo-laststepquseddoor)

<a name="uo-laststepquseddoor-firme-c"></a>
### Firme C#

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? value);
```

Legge o modifica manualmente il flag di tentativo di apertura della porta dell'ultimo comando StepQ.

<a name="uo-laststepquseddoor-parametri"></a>
### Parametri

- `value` — Intero facoltativo. Esattamente questo numero viene memorizzato con l'argomento; senza argomenti, la lettura viene eseguita.

<a name="uo-laststepquseddoor-valore-restituito"></a>
### Valore restituito

int — segno salvato. Il solito StepQ lo resetta a 0 e, quando moveOpenDoor è abilitato, registra il risultato di TryOpenDoorForStep: 1 se viene rilevato un tentativo, 0 altrimenti. Il modulo manuale consente altri numeri. Questa non è una porta serial o la conferma della sua apertura.

<a name="uo-laststepquseddoor-comportamento"></a>
### Comportamento

- Il controllo non legge lo stato della porta dal server. La chiamata di fallback OpenDoor non modifica la tacca di zero.
- Se StepQ fallisce anticipatamente a causa della connessione/durata, il ripristino non è ancora stato eseguito, quindi il valore precedente potrebbe rimanere.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-laststepquseddoor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-laststepquseddoor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-laststepquseddoor-1-leggi-mark---sceneggiatura-diretta"></a>
#### 1. Leggi mark - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Senza argomenti, viene letto il numero memorizzato.
- Non usarlo come ID per UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="uo-laststepquseddoor-2-reimpostare-prima-di-tentare-una-funzione-step-script"></a>
#### 2. Reimpostare prima di tentare una funzione step-script

**Parametri e flusso di esecuzione:**

- value=0 cancella il segno precedente. direzione=2 — E; corri=false.
- Il risultato StepQ e il segno della porta hanno significati diversi.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

<a name="uo-laststepquseddoor-3-salva-e-ripristina-contrassegno---classe-di-script"></a>
#### 3. Salva e ripristina contrassegno - Classe di script

**Parametri e flusso di esecuzione:**

- precedente: valore salvato.
- Il ripristino manuale non esegue alcuna azione sulla porta.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-laststepquseddoor-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
#### `UO.LastStepQUsedDoor()` — `UO.LastStepQUsedDoor()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<a name="uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
#### `UO.LastStepQUsedDoor(value)` — `UO.LastStepQUsedDoor(Any)`

**Parametri:** `value` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-move"></a>
## UO.Move

[Українська](UO-Topic-movement#uo-move) · [Русский](RU-UO-Topic-movement#uo-move) · [English](EN-UO-Topic-movement#uo-move) · [Deutsch](DE-UO-Topic-movement#uo-move) · [Français](FR-UO-Topic-movement#uo-move) · [Italiano](IT-UO-Topic-movement#uo-move) · [Español](ES-UO-Topic-movement#uo-move) · [繁體中文](ZH-TW-UO-Topic-movement#uo-move) · [日本語](JA-UO-Topic-movement#uo-move) · [한국어](KO-UO-Topic-movement#uo-move)

<a name="uo-move-firme-c"></a>
### Firme C#

```csharp
int UO.Move();
```

Legge se esiste un percorso automatico o passaggi di caratteri non ancora completati.

<a name="uo-move-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-move-valore-restituito"></a>
### Valore restituito

int 1 — Pathfinder è attivo o i passaggi rimangono nella coda di animazione del personaggio; 0 - mancano entrambi o il personaggio non è caricato. Questo non è il numero di passi, il risultato del raggiungimento di un obiettivo precedente o il segno di come si tiene premuto il mouse.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-move-comportamento"></a>
### Comportamento

- Il comando legge solo lo stato. Se il risultato è diverso da zero, viene aggiornato il timer compatibile TicksAnim. Vengono conteggiati anche i passaggi richiesti dal mouse/tasti mentre rimangono in coda.
- Per interrompere il percorso automatico, utilizzare MoverStop. MoveOff controlla altri passaggi della tastiera.

<a name="uo-move-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-move-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Move();
UO.Print("Move: " + Convert.ToString(result));
```

<a name="uo-move-1-mostra-stato---script-diretto"></a>
#### 1. Mostra stato - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- 0 non dimostra che l'obiettivo sia stato raggiunto: il percorso avrebbe potuto essere cancellato.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

<a name="uo-move-2-attendi-sicuramente-lo-stop---funzione-script"></a>
#### 2. Attendi sicuramente lo stop - funzione script

**Parametri e flusso di esecuzione:**

- 100 attende oltre 50 ms imposta il limite approssimativo di 5 secondi.
- Effettuare questa prova non avvia né arresta di per sé il movimento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-move-3-interrompi-percorso-attivo---classe-script"></a>
#### 3. Interrompi percorso attivo - Classe script

**Parametri e flusso di esecuzione:**

- Move() controlla l'attività, MoverStop() rimuove il percorso.
- I pacchetti già inviati possono ancora essere confermati dal server.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-move-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-move-uomove--uomove"></a>
#### `UO.Move()` — `UO.Move()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Move`](IT-Runtime-Helpers-1#helper-154b50b709d95991).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](IT-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Move()

        {

            int result = bridge.Move();

            if (result != 0)

                ticksAnim = Timer();

            return result;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveoff"></a>
## UO.MoveOff

[Українська](UO-Topic-movement#uo-moveoff) · [Русский](RU-UO-Topic-movement#uo-moveoff) · [English](EN-UO-Topic-movement#uo-moveoff) · [Deutsch](DE-UO-Topic-movement#uo-moveoff) · [Français](FR-UO-Topic-movement#uo-moveoff) · [Italiano](IT-UO-Topic-movement#uo-moveoff) · [Español](ES-UO-Topic-movement#uo-moveoff) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveoff) · [日本語](JA-UO-Topic-movement#uo-moveoff) · [한국어](KO-UO-Topic-movement#uo-moveoff)

<a name="uo-moveoff-firme-c"></a>
### Firme C#

```csharp
void UO.MoveOff();
```

Disabilita i passaggi chiave PMove compatibili.

<a name="uo-moveoff-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-moveoff-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

<a name="uo-moveoff-comportamento"></a>
### Comportamento

- Modifica il flag MoveEnabled nello stato di runtime. Questo non è un blocco caratteri universale: NewMoveXY, MoveXYZ, Step e mouse non sono controllati da questo flag.
- MoveOff non arresta un Pathfinder già in esecuzione; richiede MoverStop.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-moveoff-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-moveoff-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="uo-moveoff-1-modifica-risoluzione-passaggio-chiave---script-diretto"></a>
#### 1. Modifica risoluzione passaggio chiave - Script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Il flag PMove viene modificato, senza alcun valore restituito.

```csharp
UO.MoveOff();
```

<a name="uo-moveoff-2-consenti-esplicitamente-la-successiva-funzione-script-pmove"></a>
#### 2. Consenti esplicitamente la successiva funzione script PMove

**Parametri e flusso di esecuzione:**

- MoveOn abilita i passaggi chiave prima di PMove; MoveOff si spegne dopo il normale completamento.
- Questi sono comandi sequenziali; un flag disabilitato non significa un arresto di emergenza per tutte le procedure.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

<a name="uo-moveoff-3-disattiva-i-passaggi-e-rimuovi-il-percorso-automatico-separatamente---classe-di-script"></a>
#### 3. Disattiva i passaggi e rimuovi il percorso automatico separatamente - classe di script

**Parametri e flusso di esecuzione:**

- Le due squadre controllano diversi meccanismi di movimento.
- Move() legge il percorso automatico; non considerarlo un test di MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveoff-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-moveoff-uomoveoff--uomoveoff"></a>
#### `UO.MoveOff()` — `UO.MoveOff()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](IT-Runtime-Helpers-E#helper-ea8c1cf03da978bf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](IT-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(false)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveon"></a>
## UO.MoveOn

[Українська](UO-Topic-movement#uo-moveon) · [Русский](RU-UO-Topic-movement#uo-moveon) · [English](EN-UO-Topic-movement#uo-moveon) · [Deutsch](DE-UO-Topic-movement#uo-moveon) · [Français](FR-UO-Topic-movement#uo-moveon) · [Italiano](IT-UO-Topic-movement#uo-moveon) · [Español](ES-UO-Topic-movement#uo-moveon) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveon) · [日本語](JA-UO-Topic-movement#uo-moveon) · [한국어](KO-UO-Topic-movement#uo-moveon)

<a name="uo-moveon-firme-c"></a>
### Firme C#

```csharp
void UO.MoveOn();
```

Abilita i passaggi chiave PMove compatibili.

<a name="uo-moveon-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-moveon-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

<a name="uo-moveon-comportamento"></a>
### Comportamento

- Modifica il flag MoveEnabled nello stato di runtime. Questo non è un blocco caratteri universale: NewMoveXY, MoveXYZ, Step e mouse non sono controllati da questo flag.
- MoveOff non arresta un Pathfinder già in esecuzione; richiede MoverStop.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-moveon-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-moveon-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="uo-moveon-1-modifica-risoluzione-passaggio-chiave---script-diretto"></a>
#### 1. Modifica risoluzione passaggio chiave - Script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Il flag PMove viene modificato, senza alcun valore restituito.

```csharp
UO.MoveOn();
```

<a name="uo-moveon-2-consenti-esplicitamente-la-successiva-funzione-script-pmove"></a>
#### 2. Consenti esplicitamente la successiva funzione script PMove

**Parametri e flusso di esecuzione:**

- MoveOn abilita i passaggi chiave prima di PMove; MoveOff si spegne dopo il normale completamento.
- Questi sono comandi sequenziali; un flag disabilitato non significa un arresto di emergenza per tutte le procedure.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

<a name="uo-moveon-3-ripristina-lo-spostamento-della-chiave-prima-di-pmove---classe-di-script"></a>
#### 3. Ripristina lo spostamento della chiave prima di PMove - Classe di script

**Parametri e flusso di esecuzione:**

- MoveOn abilita i passaggi chiave PMove compatibili e non restituisce un valore. Il risultato del movimento viene controllato tramite coordinate; MoveOn non controlla tutte le modalità di movimento.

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
        UO.MoveOn();
        int destinationX = UO.GetX() + 1;
        int destinationY = UO.GetY();
        UO.PMove(destinationX, destinationY);
        UO.Print($"Reached requested tile: {UO.GetX() == destinationX && UO.GetY() == destinationY}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveon-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-moveon-uomoveon--uomoveon"></a>
#### `UO.MoveOn()` — `UO.MoveOn()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOn`](IT-Runtime-Helpers-3#helper-390b4557b5fb67a5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](IT-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movexy"></a>
## UO.MoveXY

[Українська](UO-Topic-movement#uo-movexy) · [Русский](RU-UO-Topic-movement#uo-movexy) · [English](EN-UO-Topic-movement#uo-movexy) · [Deutsch](DE-UO-Topic-movement#uo-movexy) · [Français](FR-UO-Topic-movement#uo-movexy) · [Italiano](IT-UO-Topic-movement#uo-movexy) · [Español](ES-UO-Topic-movement#uo-movexy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexy) · [日本語](JA-UO-Topic-movement#uo-movexy) · [한국어](KO-UO-Topic-movement#uo-movexy)

<a name="uo-movexy-firme-c"></a>
### Firme C#

```csharp
dynamic UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running);
```

Sposta il carattere su X/Y con cinque parametri richiesti e attende il risultato.

<a name="uo-movexy-parametri"></a>
### Parametri

- `xdst` — Coordinata mondiale X della destinazione, 0..65535. Questo non è serial o una posizione all'interno di un gump.
- `ydst` - Coordinata Y mondiale della destinazione, 0..65535.
- `optimized` - true - modalità normale di ricerca e controllo del percorso da seguire; false - euristica ridotta e controllo del passo più vicino. false non disabilita l'evitamento degli ostacoli.
- `accuracy` — Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in essa. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y precisi.
- `running` - true/1 - richiesta di esecuzione, false/0 - passo. I ritardi di movimento del server persistono; Non è un moltiplicatore di velocità.

<a name="uo-movexy-valore-restituito"></a>
### Valore restituito

int 1 - al termine del controllo il personaggio si trova nella tolleranza data X/Y/Z, anche quando era già lì prima della sfida. int 0 - coordinate non valide, lancio fallito, punto non raggiunto o condizione di arresto attivata. Non è il numero di passi o serial; In caso di cancellazione d'emergenza, la procedura viene interrotta invece di tornare normalmente 0.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-movexy-comportamento"></a>
### Comportamento

- Il percorso A* completo viene creato prima del primo passaggio, in brevi porzioni tra gli aggiornamenti del client. Quando Ottimizzato=true vengono selezionate le celle 4 successive del percorso; quando false è il passo più vicino. Questo è un controllo del percorso già calcolato e non della distanza dell'intero percorso e non dei cursori della deviazione quando si sposta il mouse.
- Il guasto del server DenyWalk o un nuovo ostacolo richiede un ricalcolo dalla posizione corrente dopo aver completato la coda di passaggi. Il numero di ripetizioni e la frequenza di ricalcolo sono limitati; nessun percorso può terminare il movimento con 0.
- Il percorso appartiene alla procedura che lo ha avviato: il suo arresto di emergenza annulla il rimanente percorso automatico. Se un'altra corsa o un altro utente ha già sostituito il percorso, l'annullamento del proprietario precedente non influisce sul nuovo percorso. I passaggi già inviati non vengono richiamati.
- SetBadLocation e SetBadObject vengono utilizzati come istantanea dei divieti del runtime corrente quando viene avviato il percorso. Vengono salvati durante il ricalcolo interno. La modifica o la cancellazione degli elenchi influisce sul percorso successivo, anziché sovrascriverne uno già in corso.
- UO.LimitMove controlla la distanza: 2000 per impostazione iniziale, zero senza limite. Non esistono limiti nascosti di 4096 passi/nodi o 10000 nodi. Il lavoro procede in sezioni interrompibili. GetPathArray rispetta la soglia di stamina moveThroughNPC e moveOpenDoor.
- il timeout viene conteggiato dopo l'accettazione della richiesta e comprende le successive porzioni di ricerca e ricalcolo. stopOnStuck non considera una ricerca in corso come un carattere bloccato; Una volta completata la pianificazione, non verrà più presa in considerazione alcuna modifica della posizione. Il 1/0 finale controlla le coordinate effettive, non solo la disponibilità del percorso.
- Il risultato tiene conto della posizione locale del cliente; è ancora possibile la successiva correzione del server. L'esecuzione di comandi di movimento concorrenti da routine diverse modifica il percorso generale del personaggio.
- Le impostazioni moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost e moveBetweenTwoCorners influiscono sulle prestazioni. Gli espliciti avoidMobiles/openDoors sovrascrivono i valori corrispondenti per questa chiamata.
- Il risultato 0 non indica la causa esatta. Controlla le coordinate, la connessione, la resistenza e il registro; non ripetere il movimento all'infinito senza UO.Wait e un limite di tentativi.
- Il target Z viene preso quando viene chiamato, tolleranza Z=255. Per ulteriori restrizioni, utilizzare NewMoveXY; per selezionare l'altezza - MoveXYZ.
- Il bridge principale registra il numero di richiesta, le istanze del giocatore/Pathfinder/della mappa e l'indice della mappa. Una nuova richiesta, cambio di contesto o rifiuto definitivo dà 0; il controllo viene ripetuto dopo la lettura delle coordinate e dell'ultima richiamata. Timeout, maxSteps e callback=0 interrompono solo la richiesta salvata, non una nuova rotta straniera. Temporaneamente Bloccato, mentre il recupero è ancora attivo, non perde il possesso: l'attesa continua. Per il bridge legacy esterno senza IApiMovementOwnershipBridge, viene mantenuto il meccanismo compatibile precedente.
- Il Pathfinder generale memorizza fino a 8 divieti direzionali temporanei X/Y/Z per 2000 ms, solo in caso di movimento rifiutato della corrispondente richiesta attiva. Rotazione, sequenza sconosciuta, risincronizzazione e richiesta vecchia/estranea non creano tale divieto. Una nuova richiesta esterna e la perdita del contesto mappa/giocatore li cancella. La ricerca della geometria caricata tenta di aggirare la transizione; non conosce tutti gli ostacoli del server. Senza modificare X/Y/Z del giocatore, sono consentiti fino a 8 ricalcoli interni con una pausa di almeno 40 ms. Non esiste un percorso completo oppure il budget è esaurito: il percorso termina. L'attività coordinata viene quindi completata dopo l'elaborazione dei passaggi inviati; mobile-Follow potrebbe riprovare a causa del ritardo.

<a name="uo-movexy-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-movexy-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movexy-1-punto-esatto-a-piedi---sceneggiatura-diretta"></a>
#### 1. Punto esatto a piedi - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Xdst: due celle a est; Ydst non cambia.
- Ottimizzato=true, Precisione=0, In esecuzione=false. La chiamata restituisce il risultato una volta completata.

```csharp
var ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexy-2-oggetto-di-avvicinamento---funzione-script"></a>
#### 2. Oggetto di avvicinamento - funzione script

**Parametri e flusso di esecuzione:**

- Xdst/Ydst vengono letti dall'oggetto selezionato; deve essere un oggetto del mondo, non un oggetto all'interno del contenitore.
- Precisione=1 ti permette di avvicinarti; In esecuzione=true. Le altezze non si limitano a questa sfida.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var ok = UO.MoveXY(UO.GetX("lasttarget"), UO.GetY("lasttarget"), true, 1, true);
        UO.Print("Approach result: " + Convert.ToString(ok));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexy-3-imposta-temporaneamente-la-resistenza-minima---classe-dello-scenario"></a>
#### 3. Imposta temporaneamente la resistenza minima - classe dello scenario

**Parametri e flusso di esecuzione:**

- Sostituisci il bersaglio 1445/1690 con il tuo. La soglia di resistenza è impostata da un'impostazione separata, non dal sesto parametro MoveXY.
- Dopo una restituzione normale, viene ripristinato il valore originale. Se si verifica un'interruzione, non verranno eseguite ulteriori righe.

<a name="uo-movexy-velocità-di-guida-standard"></a>
### Velocità di guida standard

Intervallo minimo di passo: camminare - camminare 400 ms, correre 200 ms; cavalcare - camminare 200 ms, correre 100 ms.

Questi sono limiti client standard, non impostazioni definite automaticamente per il tuo shard. La velocità del server e le modalità di volo vengono conteggiate separatamente. I timer degli script possono rallentare il movimento, ma non riducono questi limiti.

Passi, percorsi, Follow, controlli mouse/tasti e mappa utilizzano la coda condivisa del personaggio. La sostituzione del percorso, la svolta o la regolazione della posizione da parte del server non annulla la pausa rimanente dopo la richiesta del passo. Dopo il ritardo, non vi è alcuna raffica veloce per compensare i fotogrammi persi. L'attesa di conferme, gli ostacoli e la scarsa comunicazione possono rallentare il movimento.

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
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.MoveXY(1445, 1690, true, 0, false);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexy-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-movexy-uomovexyxdst-ydst-optimized-accuracy-running--uomovexyanyanyanyanyany"></a>
#### `UO.MoveXY(xdst, ydst, optimized, accuracy, running)` — `UO.MoveXY(Any,Any,Any,Any,Any)`

**Parametri:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-1#helper-1d551c3e6f81d380).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::MoveTo`](IT-Runtime-Helpers-1#helper-199391bf84b8bf39): `MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "movexy":

                    return new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movexyz"></a>
## UO.MoveXYZ

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-firme-c"></a>
### Firme C#

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

Sposta il personaggio in un punto del mondo con tolleranze orizzontali e verticali separate.

<a name="uo-movexyz-parametri"></a>
### Parametri

- `x` - Richiesto int: coordinate mondiali della destinazione X, 0..65535, sulla mappa corrente. Non la coordinata gump.
- `y` - Richiesto int: coordinate mondiali della destinazione Y, 0..65535, sulla mappa corrente.
- `z` - Obbligatorio int: altitudine mondiale target -128..127. Questa è l'altezza della superficie, non il numero del piano.
- `accuracyXY` — Richiesto int. Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in questa tolleranza. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y precisi.
- `accuracyZ` — Richiesto int. Tolleranza altezza: abs (Z effettiva - Z richiesta), limitata da 0..255. Lo zero richiede un'altitudine precisa; 255 disabilita virtualmente il limite Z.
- `running` — Flag booleano obbligatorio. true/1 — richiesta di esecuzione, false/0 — passo. I ritardi di movimento del server persistono; Non è un moltiplicatore di velocità.
- `timeout` - Limite di attesa opzionale in millisecondi; un argomento mancante, 0 e un valore negativo indicano l'assenza di questo limite aggiuntivo. Il conto alla rovescia inizia dopo che il percorso è stato accettato per l'esecuzione; questo non è un limite rigido alla durata dell'intera chiamata insieme alla preparazione del percorso.
- `maxSteps` — Limite opzionale dei cambiamenti di posizione osservati, non dei pacchetti di rete. 0/negativo/assente - senza questo limite. Potrebbero essere necessari diversi passaggi tra i sondaggi, quindi questo non è un contatore di cellule accurato.
- `avoidMobiles` — Flag opzionale: true impedisce di passare attraverso i caratteri presi in considerazione; false consente il tentativo. Senza argomento, viene utilizzato moveThroughNPC. Il server potrebbe ancora negare l'accesso.
- `openDoors` — Flag opzionale per l'apertura delle porte lungo il percorso. Senza argomento, viene utilizzato moveOpenDoor; true non fornisce l'accesso alle porte chiuse.

<a name="uo-movexyz-valore-restituito"></a>
### Valore restituito

int 1 - al termine del controllo il personaggio si trova nella tolleranza data X/Y/Z, anche quando era già lì prima della sfida. int 0 - coordinate non valide, lancio fallito, punto non raggiunto o condizione di arresto attivata. Non è il numero di passi o serial; In caso di cancellazione d'emergenza, la procedura viene interrotta invece di tornare normalmente 0.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-movexyz-comportamento"></a>
### Comportamento

- Come funziona, passo 1: controlla le coordinate, la connessione configurata e le condizioni di durata. Se il carattere è già all'interno di accuracyXY e accuracyZ, ritorna immediatamente 1 senza un nuovo percorso.
- Passo 2: costruisce un percorso sulla mappa corrente tenendo conto dell'altezza della superficie, degli ostacoli e delle condizioni di passaggio selezionate. La modalità ottimizzata è abilitata nel comando qui; Non è necessario passare tale parametro a MoveXYZ.
- Passo 3: inizia a camminare o correre lungo il percorso e attende il risultato nella procedura corrente. La riga successiva alla chiamata viene eseguita al termine; l'interfaccia client continua a funzionare.
- Passo 4: Se un passo fallisce o si verifica un nuovo ostacolo, il cliente può ricalcolare il percorso dalla posizione attuale. I tentativi sono limitati. Quando si verifica un timeout o viene raggiunto il limite dei movimenti osservabili oltre il target, il movimento si ferma con 0.
- Passaggio 5: al termine del movimento, confronta gli effettivi X/Y/Z del cliente con il target. Sono obbligatori sia abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY che abs(Z-z)<=accuracyZ. Ad esempio, per il target 1279/540/20 con tolleranze 1 e 2 X=1278..1280, Y=539..541 sono adatti, Z=18..22.
- La forma minima contiene sei argomenti: UO.MoveXYZ(1279,540,20,1,2,true). Ulteriori argomenti vengono aggiunti a destra nell'ordine timeout, maxSteps, avoidMobiles, openDoors. Per specificare openDoors è necessario superare anche le posizioni precedenti; gli spazi vuoti tra le virgole non sono supportati.
- Differenza da NewMoveXY: MoveXYZ prende l'altezza del target come terzo argomento. NewMoveXY ha un terzo argomento di Ottimizzato; Non puoi trasferire l'altitudine lì. MoveXYZ non dispone di callback in questo runtime.
- Il percorso appartiene alla procedura che lo ha avviato: il suo arresto di emergenza annulla il rimanente percorso automatico. Se un'altra corsa o un altro utente ha già sostituito il percorso, l'annullamento del proprietario precedente non influisce sul nuovo percorso. I passaggi già inviati non vengono richiamati.
- SetBadLocation e SetBadObject vengono utilizzati come istantanea dei divieti del runtime corrente quando viene avviato il percorso. Vengono salvati durante il ricalcolo interno. La modifica o la cancellazione degli elenchi influisce sul percorso successivo, anziché sovrascriverne uno già in corso.
- UO.LimitMove controlla la distanza: 2000 per impostazione iniziale, zero senza limite. Non esistono limiti nascosti di 4096 passi/nodi o 10000 nodi. Il lavoro procede in sezioni interrompibili. GetPathArray rispetta la soglia di stamina moveThroughNPC e moveOpenDoor.
- il timeout viene conteggiato dopo l'accettazione della richiesta e comprende le successive porzioni di ricerca e ricalcolo. stopOnStuck non considera una ricerca in corso come un carattere bloccato; Una volta completata la pianificazione, non verrà più presa in considerazione alcuna modifica della posizione. Il 1/0 finale controlla le coordinate effettive, non solo la disponibilità del percorso.
- Il risultato tiene conto della posizione locale del cliente; è ancora possibile la successiva correzione del server. L'esecuzione di comandi di movimento concorrenti da routine diverse modifica il percorso generale del personaggio.
- Le impostazioni moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost e moveBetweenTwoCorners influiscono sulle prestazioni. Gli espliciti avoidMobiles/openDoors sovrascrivono i valori corrispondenti per questa chiamata.
- Il risultato 0 non indica la causa esatta. Controlla le coordinate, la connessione, la resistenza e il registro; non ripetere il movimento all'infinito senza UO.Wait e un limite di tentativi.
- Il bridge principale registra il numero di richiesta, le istanze del giocatore/Pathfinder/della mappa e l'indice della mappa. Una nuova richiesta, cambio di contesto o rifiuto definitivo dà 0; il controllo viene ripetuto dopo la lettura delle coordinate e dell'ultima richiamata. Timeout, maxSteps e callback=0 interrompono solo la richiesta salvata, non una nuova rotta straniera. Temporaneamente Bloccato, mentre il recupero è ancora attivo, non perde il possesso: l'attesa continua. Per il bridge legacy esterno senza IApiMovementOwnershipBridge, viene mantenuto il meccanismo compatibile precedente.
- Il Pathfinder generale memorizza fino a 8 divieti direzionali temporanei X/Y/Z per 2000 ms, solo in caso di movimento rifiutato della corrispondente richiesta attiva. Rotazione, sequenza sconosciuta, risincronizzazione e richiesta vecchia/estranea non creano tale divieto. Una nuova richiesta esterna e la perdita del contesto mappa/giocatore li cancella. La ricerca della geometria caricata tenta di aggirare la transizione; non conosce tutti gli ostacoli del server. Senza modificare X/Y/Z del giocatore, sono consentiti fino a 8 ricalcoli interni con una pausa di almeno 40 ms. Non esiste un percorso completo oppure il budget è esaurito: il percorso termina. L'attività coordinata viene quindi completata dopo l'elaborazione dei passaggi inviati; mobile-Follow potrebbe riprovare a causa del ritardo.

<a name="uo-movexyz-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-movexyz-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-cella-vicina-alla-stessa-altezza---scrittura-diretta"></a>
#### 1. Cella vicina alla stessa altezza - scrittura diretta

**Parametri e flusso di esecuzione:**

- x/y/z è il punto target. accuracyXY=0 e accuracyZ=0 richiedono una posizione precisa.
- correre=false - camminare. Se la superficie adiacente ha un'altezza diversa, il risultato potrebbe essere 0.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-avvicinarsi-ad-un-punto-allaltezza-richiesta-e-verificare-il-risultato---funzione-script"></a>
#### 2. Avvicinarsi ad un punto all'altezza richiesta e verificare il risultato - funzione script

**Parametri e flusso di esecuzione:**

- Preparazione: il personaggio deve essere nel gioco e il punto deve esistere sulla mappa corrente. 1279/540/20 sono coordinate di allenamento: sostituiscile con il tuo punto disponibile, inclusa l'altezza effettiva della superficie.
- 1. destinationX=1279 è il primo argomento, la coordinata mondiale X del bersaglio.
- 2. destinationY=540 è il secondo argomento, la coordinata mondiale Y del bersaglio.
- 3. destinationZ=20 — terzo argomento, altezza. La squadra deve trovare un passaggio o una scala; il valore 20 di per sé non si trasferisce al pavimento.
- 4. accuracyXY=1 ti consente di finire entro una cella lungo ciascuna coordinata orizzontale. È adatta anche la cella diagonalmente adiacente.
- 5. accuracyZ=2 consente altezze da 18 a 22 compreso. Una corrispondenza X/Y su un altro piano non è sufficiente per avere successo.
- 6. running=true richiede esecuzione. Per camminare, sostituisci true con false.
- 7. timeout=8000 limita l'attesa dopo l'inizio del percorso a otto secondi. Trascorso questo tempo, mentre il movimento è ancora in corso, il comando lo ferma e restituisce 0.
- 8. maxSteps=100 limita il numero di cambiamenti di posizione osservati. Questo non è il numero esatto di quadrati attraversati; possono verificarsi più passaggi tra i sondaggi.
- 9. avoidMobiles=true impedisce di passare attraverso i caratteri presi in considerazione nel calcolo del percorso.
- 10. openDoors=true consente tentativi di aprire porte lungo il percorso. Questo flag non aggira una porta chiusa o le restrizioni del server.
- raggiunto riceve int 1 o 0 al termine della chiamata. se raggiunto == 1 esegue il ramo con successo; altrimenti gestisce il mancato raggiungimento dell'obiettivo senza ripetere all'infinito il comando.
- L'ultima riga stampa l'attuale X/Y/Z per il controllo. Se la procedura si interrompe, non verranno eseguite ulteriori righe, incluso questo output.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3-correre-con-limiti-e-divieto-di-aprire-le-porte---classe-scenario"></a>
#### 3. Correre con limiti e divieto di aprire le porte - classe scenario

**Parametri e flusso di esecuzione:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- timeout=5000, maxSteps=60 dei movimenti osservati, avoidMobiles=true e openDoors=false.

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
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-funzione-già-pronta-con-commenti-allinterno-dello-script---script-diretto"></a>
#### 4. Funzione già pronta con commenti all'interno dello script - script diretto

**Parametri e flusso di esecuzione:**

- Le righe con # sono commenti C#: vengono salvate durante la copia e non vengono eseguite. L'esempio contiene entrambe le parti necessarie: la funzione GoToPoint e la procedura eseguibile Main.
- Tutti e sei i parametri GoToPoint vengono passati a MoveXYZ senza modifiche. All'interno della funzione sono specificati quattro parametri aggiuntivi: 8000 ms, 100 cambiamenti di posizione osservati, spostamento dei caratteri e apertura della porta.
- Allo scopo sono adatti 1279/540/20 con tolleranze 1/2 X=1278..1280, Y=539..541, Z=18..22. Un punto ad un'altra quota oltre 18..22 non è considerato raggiunto.
- Questo è un wrapper attorno al comando reale e non una seconda implementazione del pathfinding nello script. Non chiama un GetPathArray extra e non attiva infiniti tentativi. Se non viene raggiunto, la procedura chiamante riceve 0 e sceglie un'ulteriore azione.

<a name="uo-movexyz-velocità-di-guida-standard"></a>
### Velocità di guida standard

Intervallo minimo di passo: camminare - camminare 400 ms, correre 200 ms; cavalcare - camminare 200 ms, correre 100 ms.

Questi sono limiti client standard, non impostazioni definite automaticamente per il tuo shard. La velocità del server e le modalità di volo vengono conteggiate separatamente. I timer degli script possono rallentare il movimento, ma non riducono questi limiti.

Passi, percorsi, Follow, controlli mouse/tasti e mappa utilizzano la coda condivisa del personaggio. La sostituzione del percorso, la svolta o la regolazione della posizione da parte del server non annulla la pausa rimanente dopo la richiesta del passo. Dopo il ritardo, non vi è alcuna raffica veloce per compensare i fotogrammi persi. L'attesa di conferme, gli ostacoli e la scarsa comunicazione possono rallentare il movimento.

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexyz-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
#### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](IT-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](IT-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
#### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](IT-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](IT-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
#### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](IT-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](IT-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
#### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](IT-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](IT-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](IT-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](IT-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
## UO.MoverStop

[Українська](UO-Topic-movement#uo-moverstop) · [Русский](RU-UO-Topic-movement#uo-moverstop) · [English](EN-UO-Topic-movement#uo-moverstop) · [Deutsch](DE-UO-Topic-movement#uo-moverstop) · [Français](FR-UO-Topic-movement#uo-moverstop) · [Italiano](IT-UO-Topic-movement#uo-moverstop) · [Español](ES-UO-Topic-movement#uo-moverstop) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moverstop) · [日本語](JA-UO-Topic-movement#uo-moverstop) · [한국어](KO-UO-Topic-movement#uo-moverstop)

<a name="uo-moverstop-firme-c"></a>
### Firme C#

```csharp
void UO.MoverStop();
```

Interrompe il percorso automatico di Pathfinder.

<a name="uo-moverstop-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-moverstop-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

<a name="uo-moverstop-comportamento"></a>
### Comportamento

- Rimuove il movimento automatico locale. I passaggi già inviati e le conferme del server non vengono richiamati.
- Questo non è TerminateAll: l'esecuzione delle restanti righe di script e di altre procedure continua.

<a name="uo-moverstop-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-moverstop-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="uo-moverstop-1-rimuovi-percorso---script-diretto"></a>
#### 1. Rimuovi percorso - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Il comando non restituisce un codice di successo.

```csharp
UO.MoverStop();
```

<a name="uo-moverstop-2-fermati-solo-quando-il-percorso-è-attivo---funzione-script"></a>
#### 2. Fermati solo quando il percorso è attivo - funzione script

**Parametri e flusso di esecuzione:**

- Move() legge il movimento automatico.
- Print — messaggio di script locale; non è una conferma del server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moverstop-3-smetti-di-muoverti-e-controlla-la-posizione---classe-di-script"></a>
#### 3. Smetti di muoverti e controlla la posizione - classe di script

**Parametri e flusso di esecuzione:**

- UO.Wait=100 ms consente al client di elaborare gli eventi successivi.
- Dopo l'arresto le coordinate vengono lette separatamente; il ritardo non garantisce la ricezione di tutti i riconoscimenti di rete.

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moverstop-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-moverstop-uomoverstop--uomoverstop"></a>
#### `UO.MoverStop()` — `UO.MoverStop()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-C#helper-cb77bbb81037f93d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](IT-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moving"></a>
## UO.Moving

[Українська](UO-Topic-movement#uo-moving) · [Русский](RU-UO-Topic-movement#uo-moving) · [English](EN-UO-Topic-movement#uo-moving) · [Deutsch](DE-UO-Topic-movement#uo-moving) · [Français](FR-UO-Topic-movement#uo-moving) · [Italiano](IT-UO-Topic-movement#uo-moving) · [Español](ES-UO-Topic-movement#uo-moving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moving) · [日本語](JA-UO-Topic-movement#uo-moving) · [한국어](KO-UO-Topic-movement#uo-moving)

<a name="uo-moving-firme-c"></a>
### Firme C#

```csharp
int UO.Moving();
```

Controlla il movimento del tuo personaggio.

<a name="uo-moving-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-moving-valore-restituito"></a>
### Valore restituito

int bool (1/0): 1 - Pathfinder automatico è attivo o ci sono ancora passaggi nella coda del personaggio; 0 - mancano entrambi oppure il personaggio non è caricato. Questa non è una conferma del raggiungimento di un obiettivo o del numero di passaggi.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-moving-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-moving-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-moving-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="uo-moving-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo — numero 1 o 0; Il testo del messaggio serve come esempio di elaborazione del ramo.
- 1 - il Pathfinder automatico è attivo o ci sono ancora dei passaggi nella coda del personaggio; 0 - mancano entrambi o il personaggio non è caricato. Questa non è una conferma del raggiungimento di un obiettivo o del numero di passaggi.

```csharp
var active = UO.Moving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moving-2-il-controllo-della-presenza-di-un-personaggio-è-una-funzione-della-sceneggiatura"></a>
#### 2. Il controllo della presenza di un personaggio è una funzione della sceneggiatura

**Parametri e flusso di esecuzione:**

- Il comando non ha argomenti oggetto: anche dopo Exists(self), legge solo il proprio stato.
- Exists(self) controlla il carico del giocatore separatamente dal flag richiesto. Il mondo può cambiare tra un controllo e l'altro.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.Moving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moving-3-nota-il-cambiamento-di-stato-senza-attendere-indefinitamente-classe-di-script"></a>
#### 3. Nota il cambiamento di stato senza attendere indefinitamente: classe di script

**Parametri e flusso di esecuzione:**

- Le due chiamate senza argomenti leggono self; UO.Wait(500) - pausa per mezzo secondo.
- Vengono confrontate due istantanee di flag. Le transizioni tra le inquadrature possono essere saltate; non è un abbonamento a tutti gli eventi del server.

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
        var before = UO.Moving();
        await Delay(500);
        var after = UO.Moving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moving-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-moving-uomoving--uomoving"></a>
#### `UO.Moving()` — `UO.Moving()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Moving]`](IT-Runtime-Helpers-F#helper-f340681abf4115e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](IT-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsMoving()
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](IT-API-UO-LimitMove) — Limite della distanza di movimento. UO.LimitMove controlla la distanza: 2000 per impostazione iniziale, zero senza limite. Non esistono limiti nascosti di 4096 passi/nodi o 10000 nodi. Il lavoro procede in sezioni interrompibili. GetPathArray rispetta la soglia di stamina moveThroughNPC e moveOpenDoor.

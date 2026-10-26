[Українська](UO-Topic-boats) · [Русский](RU-UO-Topic-boats) · [English](EN-UO-Topic-boats) · [Deutsch](DE-UO-Topic-boats) · [Français](FR-UO-Topic-boats) · [Italiano](IT-UO-Topic-boats) · [Español](ES-UO-Topic-boats) · [繁體中文](ZH-TW-UO-Topic-boats) · [日本語](JA-UO-Topic-boats) · [한국어](KO-UO-Topic-boats)

# Barche

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Controllare il movimento e l'arresto della barca; La disponibilità della squadra è determinata dalla barca e dal server attuali.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| MoveBoat | [UO.MoveBoat](IT-UO-Topic-boats#uomoveboat-1) |
| StopBoat | [UO.StopBoat](IT-UO-Topic-boats#uostopboat-1) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Controllo della barca

[UO.MoveBoat](IT-UO-Topic-boats#uomoveboat-1) · [UO.StopBoat](IT-UO-Topic-boats#uostopboat-1)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.MoveBoat

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-boats#uomoveboat-1)

```csharp
UO.MoveBoat(0, 1);
```

### UO.StopBoat

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-boats#uostopboat-1)

```csharp
UO.StopBoat();
```

## Riferimento completo dei comandi

---

<a name="uo-moveboat"></a>
## UO.MoveBoat

[Українська](UO-Topic-boats#uomoveboat-1) · [Русский](RU-UO-Topic-boats#uomoveboat-1) · [English](EN-UO-Topic-boats#uomoveboat-1) · [Deutsch](DE-UO-Topic-boats#uomoveboat-1) · [Français](FR-UO-Topic-boats#uomoveboat-1) · [Italiano](IT-UO-Topic-boats#uomoveboat-1) · [Español](ES-UO-Topic-boats#uomoveboat-1) · [繁體中文](ZH-TW-UO-Topic-boats#uomoveboat-1) · [日本語](JA-UO-Topic-boats#uomoveboat-1) · [한국어](KO-UO-Topic-boats#uomoveboat-1)

<a name="uo-moveboat-firme-c"></a>
### Firme C#

```csharp
void UO.MoveBoat(object? direction, object? speed);
```

Richiede la direzione e la velocità della barca.

<a name="uo-moveboat-parametri"></a>
### Parametri

- `direction` - int, bit bassi 3 specificano la direzione 0..7: N,NE,E,SE,S,SW,W,NW.
- `speed` - int, limitato a 0..255 e ridotto a byte; 0—richiesta di arresto. Codice del protocollo, non velocità in celle/secondo.

<a name="uo-moveboat-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-moveboat-comportamento"></a>
### Comportamento

- Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direzione&7), clamp(velocità,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.
- Non sposta il personaggio attraverso Pathfinder, non attende un passo e non restituisce le coordinate della barca. Il server può rifiutare la richiesta.

<a name="uo-moveboat-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-moveboat-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede la direzione e la velocità della barca.

```csharp
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direzione&7), clamp(velocità,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="uo-moveboat-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non sposta il personaggio attraverso Pathfinder, non attende un passo e non restituisce le coordinate della barca. Il server può rifiutare la richiesta.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveboat-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-moveboat-uomoveboatdirection-speed--uomoveboatanyany"></a>
#### `UO.MoveBoat(direction, speed)` — `UO.MoveBoat(Any,Any)`

**Parametri:** `direction` (Any), `speed` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-7#helper-7779ba0956bfcc20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](IT-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stopboat"></a>
## UO.StopBoat

[Українська](UO-Topic-boats#uostopboat-1) · [Русский](RU-UO-Topic-boats#uostopboat-1) · [English](EN-UO-Topic-boats#uostopboat-1) · [Deutsch](DE-UO-Topic-boats#uostopboat-1) · [Français](FR-UO-Topic-boats#uostopboat-1) · [Italiano](IT-UO-Topic-boats#uostopboat-1) · [Español](ES-UO-Topic-boats#uostopboat-1) · [繁體中文](ZH-TW-UO-Topic-boats#uostopboat-1) · [日本語](JA-UO-Topic-boats#uostopboat-1) · [한국어](KO-UO-Topic-boats#uostopboat-1)

<a name="uo-stopboat-firme-c"></a>
### Firme C#

```csharp
void UO.StopBoat();
```

Richiede alla barca di fermarsi.

<a name="uo-stopboat-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-stopboat-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-stopboat-comportamento"></a>
### Comportamento

- StopBoat chiama BoatMovingManager.MoveRequest con Player.Direction (o Nord senza Player) e speed=0. La richiesta non restituisce la posizione del server della barca.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

<a name="uo-stopboat-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-stopboat-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="uo-stopboat-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede alla barca di fermarsi.

```csharp
UO.StopBoat();
```

<a name="uo-stopboat-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- StopBoat chiama BoatMovingManager.MoveRequest con Player.Direction (o Nord senza Player) e speed=0. La richiesta non restituisce la posizione del server della barca.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stopboat-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stopboat-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-stopboat-uostopboat--uostopboat"></a>
#### `UO.StopBoat()` — `UO.StopBoat()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-e460f47bf939d01c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](IT-Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

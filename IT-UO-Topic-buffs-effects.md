[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Buff ed effetti

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Pannello di controllo degli effetti e dello stato. Un controllo di stato negativo non significa che tutti i possibili effetti siano assenti.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](IT-UO-Topic-buffs-effects#uogetbuffbarinfo-1) |
| Poison | [UO.Poisoned](IT-UO-Topic-character-Part-4#uopoisoned) |
| Paralyze | [UO.Paralyzed](IT-UO-Topic-character-Part-4#uoparalyzed) |
| Frozen | [UO.Frozen](IT-UO-Topic-character#uofrozen) |
| Flying | [UO.Flying](IT-UO-Topic-character#uoflying) |
| Resistenza | [UO.GetResist](IT-UO-Topic-character-Part-2#uogetresist) · [UO.GetPhysicalResist](IT-UO-Topic-character-Part-2#uogetphysicalresist) · [UO.GetFireResist](IT-UO-Topic-character-Part-2#uogetfireresist) · [UO.GetColdResist](IT-UO-Topic-character#uogetcoldresist) · [UO.GetPoisonResist](IT-UO-Topic-character-Part-2#uogetpoisonresist) · [UO.GetEnergyResist](IT-UO-Topic-character#uogetenergyresist) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Buff Bar

[UO.GetBuffBarInfo](IT-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetBuffBarInfo

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-character-Part-4#uoparalyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Riferimento completo dei comandi

---

<a name="uo-getbuffbarinfo"></a>
## UO.GetBuffBarInfo

[Українська](UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Русский](RU-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [English](EN-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Deutsch](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Français](FR-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Italiano](IT-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Español](ES-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [繁體中文](ZH-TW-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [日本語](JA-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [한국어](KO-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

<a name="uo-getbuffbarinfo-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetBuffBarInfo();
```

Restituisce un'istantanea delle icone dei buff del personaggio corrente.

<a name="uo-getbuffbarinfo-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getbuffbarinfo-valore-restituito"></a>
### Valore restituito

Matrice di righe di formato type|graphic|remainingMilliseconds|testo. remainingMilliseconds=-1 per Timer=uint.MaxValue; altrimenti max(0,Timer-Time.Ticks). Nessun carattere/icona: array vuoto.

<a name="uo-getbuffbarinfo-comportamento"></a>
### Comportamento

- I dati vengono presi da Player.BuffIcons.Values, senza una richiesta al server. Il valore remainingMilliseconds si riferisce al timer del client e potrebbe non essere aggiornato; -1 denota un timer indefinito, non un errore. Il testo può contenere | caratteri, quindi non è previsto che contenga esattamente quattro parole semplici.

<a name="uo-getbuffbarinfo-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getbuffbarinfo-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getbuffbarinfo-1-visualizza-unistantanea-della-barra-dei-buff---script-diretto"></a>
#### 1. Visualizza un'istantanea della barra dei buff - script diretto

**Parametri e flusso di esecuzione:**

- Ogni riga contiene type, graphic, resto del timer e testo.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-2-numero-di-potenziamenti-conosciuti---funzione-script"></a>
#### 2. Numero di potenziamenti conosciuti - funzione script

**Parametri e flusso di esecuzione:**

- La dimensione riflette le icone del client corrente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-3-scatto-fresco-dopo-una-pausa---lezione-di-sceneggiatura"></a>
#### 3. Scatto fresco dopo una pausa - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- La nuova chiamata rilegge il set corrente; il vecchio array rimane un'istantanea.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getbuffbarinfo-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getbuffbarinfo-uogetbuffbarinfo--uogetbuffbarinfo"></a>
#### `UO.GetBuffBarInfo()` — `UO.GetBuffBarInfo()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-02a5ab52bd6b37e4).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](IT-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

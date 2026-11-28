[Українська](API-UO-OpenContainer) · [Русский](RU-API-UO-OpenContainer) · [English](EN-API-UO-OpenContainer) · [Deutsch](DE-API-UO-OpenContainer) · [Français](FR-API-UO-OpenContainer) · [Italiano](IT-API-UO-OpenContainer) · [Español](ES-API-UO-OpenContainer) · [繁體中文](ZH-TW-API-UO-OpenContainer) · [日本語](JA-API-UO-OpenContainer) · [한국어](KO-API-UO-OpenContainer)

# UO.OpenContainer

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.OpenContainer(object? id);
void UO.OpenContainer(object? id, object? timeout);
```

Richieste di apertura di un contenitore.

## Parametri

- `id` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `timeout` - Opzionale int, millisecondi; l'impostazione predefinita è 0. Un valore negativo non aggiunge anticipazione.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.OpenContainer chiama UseObject(id), quindi UO.Wait(timeout) solo se timeout>0. La pausa è fissa; la presenza/il contenuto del contenitore non vengono controllati.
- Senza timeout non c'è pausa. La fine della pausa non deve essere considerata come prova che il contenuto sia stato aperto o completamente caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.OpenContainer");
UO.OpenContainer("lasttarget");
```

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richieste di apertura di un contenitore.

```csharp
UO.OpenContainer("lasttarget");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.OpenContainer chiama UseObject(id), quindi UO.Wait(timeout) solo se timeout>0. La pausa è fissa; la presenza/il contenuto del contenitore non vengono controllati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.OpenContainer("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Senza timeout non c'è pausa. La fine della pausa non deve essere considerata come prova che il contenuto sia stato aperto o completamente caricato.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.OpenContainer(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

### `UO.OpenContainer(id)` — `UO.OpenContainer(Any)`

**Parametri:** `id` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](IT-Runtime-Helpers-1#helper-16d312481b015d81).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](IT-Runtime-Helpers-8#helper-84a5017954c13902): `bridge.OpenContainer(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id) => bridge.OpenContainer(GetObject(id), 0);
```

### `UO.OpenContainer(id, timeout)` — `UO.OpenContainer(Any,Any)`

**Parametri:** `id` (Any), `timeout` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](IT-Runtime-Helpers-4#helper-420f7647ab5de84e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](IT-Runtime-Helpers-8#helper-84a5017954c13902): `bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

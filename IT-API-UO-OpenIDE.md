[Українська](API-UO-OpenIDE) · [Русский](RU-API-UO-OpenIDE) · [English](EN-API-UO-OpenIDE) · [Deutsch](DE-API-UO-OpenIDE) · [Français](FR-API-UO-OpenIDE) · [Italiano](IT-API-UO-OpenIDE) · [Español](ES-API-UO-OpenIDE) · [繁體中文](ZH-TW-API-UO-OpenIDE) · [日本語](JA-API-UO-OpenIDE) · [한국어](KO-API-UO-OpenIDE)

# UO.OpenIDE

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? filePath);
```

## Parametri

- `filePath` — Percorso facoltativo. Spazio vuoto/bianco: apre l'editor senza selezionare un file; il relativo viene risolto da _manager.AutoloadPath, l'assoluto viene preservato.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.OpenIDE prepara il percorso richiesto, quindi Invoke chiama BadNewbieScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.
- L'editor è una finestra grafica, non un'applicazione esterna Launch. La lettura/visualizzazione del file dipende dall'esistenza del percorso e dalla logica dell'editor.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.OpenIDE");
UO.OpenIDE();
```

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Apre l'editor grafico C# IDE.

```csharp
UO.OpenIDE();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.OpenIDE prepara il percorso richiesto, quindi Invoke chiama BadNewbieScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'editor è una finestra grafica, non un'applicazione esterna Launch. La lettura/visualizzazione del file dipende dall'esistenza del percorso e dalla logica dell'editor.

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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

### `UO.OpenIDE()` — `UO.OpenIDE()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](IT-Runtime-Helpers-B#helper-b5e0620052939f11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](IT-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(string.Empty)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```

### `UO.OpenIDE(filePath)` — `UO.OpenIDE(Any)`

**Parametri:** `filePath` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](IT-Runtime-Helpers-5#helper-5cf2a477abae6eea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](IT-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(filePath.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `filePath.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

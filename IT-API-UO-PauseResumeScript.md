[Українська](API-UO-PauseResumeScript) · [Русский](RU-API-UO-PauseResumeScript) · [English](EN-API-UO-PauseResumeScript) · [Deutsch](DE-API-UO-PauseResumeScript) · [Français](FR-API-UO-PauseResumeScript) · [Italiano](IT-API-UO-PauseResumeScript) · [Español](ES-API-UO-PauseResumeScript) · [繁體中文](ZH-TW-API-UO-PauseResumeScript) · [日本語](JA-API-UO-PauseResumeScript) · [한국어](KO-API-UO-PauseResumeScript)

# UO.PauseResumeScript

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.PauseResumeScript(object? scriptIndex);
```

Attiva/disattiva la pausa manuale di una corsa attiva. Utilizzare per interrompere temporaneamente l'estrazione o un'altra procedura senza perdere i progressi attuali.

## Parametri

- `scriptIndex` - Obbligatorio ScriptIndex - indice di lancio attuale: 0 significa il primo, poi 1, 2... Passalo GetScriptsList; non è serial, il nome del file, e non il risultato di StartScript. Un indice negativo/mancante non cambia nulla.

## Valore restituito

void - nessun valore restituito. Non confrontare la chiamata con true/1. Verificare lo stato leggendo separatamente GetScriptState; il risultato di tale lettura è 0 (nessuna partenza), 1 (corsa), 2 (pausa).

## Comportamento

- Funziona solo con le esecuzioni della sessione corrente. Una scheda aperta senza esecuzione non è un avvio attivo. L'arresto non elimina il file originale né interrompe la connessione al server.
- Gli indici sono dinamici: le posizioni possono spostarsi dopo il completamento di un'altra corsa. Più chiamate API non sono un'operazione atomica. Gli esempi sono progettati per l'assenza di modifiche parallele all'elenco; cercare nuovamente il lancio desiderato prima dell'azione e non memorizzare l'indice tramite UO.Wait.
- Si tratta di un'opzione, non di un comando "continua sempre". Le pause manuali e automatiche sono indipendenti: il passaggio a manuale non rimuove la pausa di interruzione della connessione. Il codice 2 non spiega il motivo della pausa. Se interrompi il tuo lancio in questo modo, non sarà possibile effettuare la chiamata successiva per continuarlo; riprendere da IDE/manager o altro script.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.PauseResumeScript(index); break; }
```

### 1. Attiva/disattiva pausa per nome - script diretto

**Parametri e flusso di esecuzione:**

- MineOre è un esempio del nome visualizzato di una procedura già in esecuzione. FindNamedRun restituisce il primo indice corrispondente o -1. Chiamata da altro controllore; richiamando di nuovo si ripristina la pausa manuale.
- Gli indici sono dinamici: le posizioni possono spostarsi dopo il completamento di un'altra corsa. Più chiamate API non sono un'operazione atomica. Gli esempi sono progettati per l'assenza di modifiche parallele all'elenco; cercare nuovamente il lancio desiderato prima dell'azione e non memorizzare l'indice tramite UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.PauseResumeScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Mettere in pausa un avvio in esecuzione - funzione script

**Parametri e flusso di esecuzione:**

- Il segno di spunta == 1 limita l'azione a un trigger in esecuzione. Il valore 2 non viene utilizzato come indicazione di "cancellazione pausa manuale" perché potrebbe indicare assenza di comunicazione.
- Gli indici sono dinamici: le posizioni possono spostarsi dopo il completamento di un'altra corsa. Più chiamate API non sono un'operazione atomica. Gli esempi sono progettati per l'assenza di modifiche parallele all'elenco; cercare nuovamente il lancio desiderato prima dell'azione e non memorizzare l'indice tramite UO.Wait.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 1))
        {
            UO.PauseResumeScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Seleziona esegui per file - classe di script

**Parametri e flusso di esecuzione:**

- Sostituisci il percorso assoluto con il tuo. FindFileRun confronta i percorsi senza distinzione tra maiuscole e minuscole e restituisce la prima esecuzione di questo file; È possibile eseguire diverse procedure in un unico file.
- Gli indici sono dinamici: le posizioni possono spostarsi dopo il completamento di un'altra corsa. Più chiamate API non sono un'operazione atomica. Gli esempi sono progettati per l'assenza di modifiche parallele all'elenco; cercare nuovamente il lancio desiderato prima dell'azione e non memorizzare l'indice tramite UO.Wait.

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.PauseResumeScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

### `UO.PauseResumeScript(scriptIndex)` — `UO.PauseResumeScript(Any)`

**Parametri:** `scriptIndex` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-ee0180e0a4ce62fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`](IT-Runtime-Helpers-E#helper-eb45b6d1694177c2): `bridge.PauseResumeScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "pauseresumescript": bridge.PauseResumeScript(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

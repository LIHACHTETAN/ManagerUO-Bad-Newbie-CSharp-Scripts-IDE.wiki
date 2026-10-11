[Українська](API-UO-WaitGump) · [Русский](RU-API-UO-WaitGump) · [English](EN-API-UO-WaitGump) · [Deutsch](DE-API-UO-WaitGump) · [Français](FR-API-UO-WaitGump) · [Italiano](IT-API-UO-WaitGump) · [Español](ES-API-UO-WaitGump) · [繁體中文](ZH-TW-API-UO-WaitGump) · [日本語](JA-API-UO-WaitGump) · [한국어](KO-API-UO-WaitGump)

# UO.WaitGump

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.WaitGump(object? arg0);
void UO.WaitGump(object? arg0, object? arg1);
void UO.WaitGump(object? arg0, object? arg1, object? arg2);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Registra una sequenza di risposte singole ai pulsanti. L'esecuzione dello script continua immediatamente; l'assenza di una finestra non causa un ritardo di 30 secondi.

## Parametri

- `triggerId` - int ButtonID o numerico string. Una riga può contenere una sequenza fino a | o una virgola. I moduli con argomenti 2..16 accettano una sequenza; consentono anche array e sequenze nidificate. Tutti i ID vengono risolti prima della registrazione. Una sequenza vuota, più di 256 pulsanti client in sospeso o l'annidamento di più di 32 livelli causeranno un errore senza registrazione parziale.
- `Value` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger1` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger2` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger3` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger4` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger5` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger6` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger7` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger8` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger9` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger10` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger11` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger12` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger13` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger14` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger15` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.
- `trigger16` — Elemento di sequenza: int ButtonID, numerico string, stringa con |/virgola o array di tali elementi. L'ordine è da sinistra a destra. Si applicano i limiti e le regole generali triggerId. Valore è il nome dell'unico parametro nella forma object?, che accetta anche un array.

## Valore restituito

void - non restituisce nulla: né successo, né un nuovo valore, né conferma del server.

## Comportamento

- Cerca un vero pulsante di attivazione con il ButtonID desiderato; I pulsanti per cambiare pagina e finestra senza il pulsante richiesto vengono saltati. I successivi ID non bypassano il primo in attesa. Per una consegna di markup: non più di una risposta in una finestra. Il markup aggiornato può utilizzare lo stesso oggetto finestra.
- Il successivo WaitGump dello stesso script completa la sequenza in sospeso. La ricerca non è limitata al GumpID: usa NumGumpButton o SendGumpSelect per una selezione precisa. ButtonID=0 funzionerà solo se esiste un pulsante di attivazione esistente con ID 0; Questa non è una chiusura universale.
- Il normale completamento della procedura risparmia l'attesa. Cancellando il titolare o Terminate con il suo nome si tolgono le sue attese; TerminateAll cancella tutto, compresi quelli rimasti dopo il completamento delle procedure. Cambiare il mondo cancella la coda. Le aspettative non vengono salvate nel profilo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Una risposta: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 100 — ButtonID della risposta. WaitGump lo registra prima di UseObject; un'ulteriore esecuzione non significa che il server abbia già accettato la risposta.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

### 2. Passaggi multipli: funzione script

**Parametri e flusso di esecuzione:**

- 7, 22 e 1 sono i ButtonID dei moduli sequenziali. Questi ID vengono controllati in ordine. Il numero di argomenti non specifica il ritardo; la chiamata registra l'intera sequenza.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Annulla aspettative - Classe di script

**Parametri e flusso di esecuzione:**

- La riga 7|22|1 specifica la stessa sequenza. TerminateAll cancella quindi tutti i gump pendenti e interrompe tutte le procedure; questa è un'azione globale.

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```

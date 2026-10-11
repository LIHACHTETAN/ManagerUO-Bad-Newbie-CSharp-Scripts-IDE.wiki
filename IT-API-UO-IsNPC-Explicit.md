[Українська](API-UO-IsNPC-Explicit) · [Русский](RU-API-UO-IsNPC-Explicit) · [English](EN-API-UO-IsNPC-Explicit) · [Deutsch](DE-API-UO-IsNPC-Explicit) · [Français](FR-API-UO-IsNPC-Explicit) · [Italiano](IT-API-UO-IsNPC-Explicit) · [Español](ES-API-UO-IsNPC-Explicit) · [繁體中文](ZH-TW-API-UO-IsNPC-Explicit) · [日本語](JA-API-UO-IsNPC-Explicit) · [한국어](KO-API-UO-IsNPC-Explicit)

# UO.IsNPC

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.IsNPC(object? arg0);
```

Controlla il mobile caricato rispetto al serial passato esplicitamente.

## Parametri

- `id` - Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. Solo IsNpc ha anche una forma senza argomenti registrati: viene utilizzato self.
- `ObjID` - Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. Solo IsNpc ha anche una forma senza argomenti registrati: viene utilizzato self.

## Valore restituito

int 1 - caricato, non cancellato mobile. int 0 - un oggetto sconosciuto serial o un oggetto remoto. Il nome IsNPC non significa "solo personaggio non giocante": anche il tuo personaggio e gli altri giocatori danno 1.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Il gestore del gioco tratta IsNpc e IsNPC come varianti con lo stesso nome; nel codice sorgente C#, utilizza l'ortografia esatta della forma pubblica. Questo risultato non può distinguere in modo affidabile il giocatore da NPC; le regole per questa distinzione dipendono dal server.

In C# i caratteri del nome fanno distinzione tra maiuscole e minuscole: UO.IsNPC richiede un argomento; la forma UO.IsNpc() senza argomenti seleziona self. Entrambi i nomi controllano mobile, giocatori inclusi, piuttosto che esclusivamente NPC.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla serial del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Questa forma C# richiede un argomento. Il proprio personaggio dà anche 1; Questo è un assegno mobile, non esclusivamente NPC.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

### 2. Seleziona il target caricato prima di leggere le coordinate - funzione script

**Parametri e flusso di esecuzione:**

- Il seriale è preso da lasttarget. Le coordinate vengono lette solo se è presente mobile noto al client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

### 3. Confronta personaggio e zaino - Classe scenario

**Parametri e flusso di esecuzione:**

- Il personaggio che entra nel mondo è mobile e lo zaino è un oggetto. Il risultato si riferisce al momento della lettura locale.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```

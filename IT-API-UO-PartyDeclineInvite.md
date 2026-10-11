[Українська](API-UO-PartyDeclineInvite) · [Русский](RU-API-UO-PartyDeclineInvite) · [English](EN-API-UO-PartyDeclineInvite) · [Deutsch](DE-API-UO-PartyDeclineInvite) · [Français](FR-API-UO-PartyDeclineInvite) · [Italiano](IT-API-UO-PartyDeclineInvite) · [Español](ES-API-UO-PartyDeclineInvite) · [繁體中文](ZH-TW-API-UO-PartyDeclineInvite) · [日本語](JA-API-UO-PartyDeclineInvite) · [한국어](KO-API-UO-PartyDeclineInvite)

# UO.PartyDeclineInvite

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.PartyDeclineInvite();
```

Rifiuta un invito di gruppo salvato.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- PartyDeclineInvite se Party.Inviter è diverso da zero, invia Send_PartyDecline e cancella Inviter. Senza invito non c'è azione.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Rifiuta un invito di gruppo salvato.

```csharp
UO.PartyDeclineInvite();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- PartyDeclineInvite se Party.Inviter è diverso da zero, invia Send_PartyDecline e cancella Inviter. Senza invito non c'è azione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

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
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

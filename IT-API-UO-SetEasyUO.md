[Українська](API-UO-SetEasyUO) · [Русский](RU-API-UO-SetEasyUO) · [English](EN-API-UO-SetEasyUO) · [Deutsch](DE-API-UO-SetEasyUO) · [Français](FR-API-UO-SetEasyUO) · [Italiano](IT-API-UO-SetEasyUO) · [Español](ES-API-UO-SetEasyUO) · [繁體中文](ZH-TW-API-UO-SetEasyUO) · [日本語](JA-API-UO-SetEasyUO) · [한국어](KO-API-UO-SetEasyUO)

# UO.SetEasyUO

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetEasyUO(object? arg0, object? arg1);
```

Scrive un valore stringa nel registro di Windows EasyUO.

## Parametri

- `number` — Numero del valore int, formattato double senza prefisso *.
- `value` - Testo fino a ToString; salvato come trasmesso.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Su Windows, apre/crea HKCU\Software\EasyUO con permesso di scrittura, SetValue(decimalNumber,valore,RegistryValueKind.string). Su altri sistemi operativi visualizza un messaggio e non lo registra.
- Si tratta di una voce permanente esterna nel registro dell'utente corrente, senza ambito runtime globale e non con il gioco serial. Gli errori di accesso al registro non vengono nascosti da questa funzione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Scrive un valore stringa nel registro di Windows EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Su Windows, apre/crea HKCU\Software\EasyUO con permesso di scrittura, SetValue(decimalNumber,valore,RegistryValueKind.String). Su altri sistemi operativi visualizza un messaggio e non lo registra.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Si tratta di una voce permanente esterna nel registro dell'utente corrente, senza ambito runtime globale e non con il gioco serial. Gli errori di accesso al registro non vengono nascosti da questa funzione.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

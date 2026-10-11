[Українська](API-UO-SetARExtParams) · [Русский](RU-API-UO-SetARExtParams) · [English](EN-API-UO-SetARExtParams) · [Deutsch](DE-API-UO-SetARExtParams) · [Français](FR-API-UO-SetARExtParams) · [Italiano](IT-API-UO-SetARExtParams) · [Español](ES-API-UO-SetARExtParams) · [繁體中文](ZH-TW-API-UO-SetARExtParams) · [日本語](JA-API-UO-SetARExtParams) · [한국어](KO-API-UO-SetARExtParams)

# UO.SetARExtParams

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

Specifica un server dall'elenco di frammenti e un carattere per l'accesso successivo. Utile quando lo script deve essere ricollegato da un certo personaggio dello stesso account.

## Parametri

- `ShardName` — Nome visualizzato opzionale del server dall'elenco degli accessi, non IP o porta. Un valore vuoto o mancante viene assunto dall'attuale ShardName. Lo spazio bianco attorno ai bordi viene rimosso.
- `CharName` - Nome facoltativo di un carattere di account esistente. Un valore vuoto o mancante prende il nome self se noto. Questo è il nome, non il numero dello slot o serial; un nome non vuoto ha la precedenza sullo slot del profilo.
- `UseAtEveryConnect` - Flag opzionale: false/0 per impostazione predefinita - selezione una tantum; true/1 o altro numero intero diverso da zero: salva la selezione per accessi futuri in questa sessione.

## Valore restituito

void - nessun valore. Questo sta impostando l'input successivo, non confermando la connessione o l'esistenza del personaggio.

## Comportamento

- Nel gestore, i nonce vengono salvati durante i tentativi di rete falliti e vengono consumati solo dopo essere entrati nel mondo. Alla connessione successiva si ritorna alle impostazioni del profilo. Una scelta persistente dura fino al termine di una nuova impostazione o del proprietario della sessione; Il file del profilo del manager non viene sovrascritto. La nuova impostazione durante il login si applica al login successivo e non viene persa una volta completato quello corrente.
- In un client grafico separato, il server viene salvato come LastServerName, il carattere viene salvato come LastCharacterManager. Dopo aver effettuato con successo il login, il carattere diventa anche l'ultimo utilizzato: la disponibilità non implica il ritorno automatico al carattere precedente. L'override permanente risiede nel processo corrente.
- Il comando stesso non abilita la riconnessione automatica e non interrompe la connessione. A tale scopo, SetARStatus, Connect e Disconnect vengono utilizzati separatamente. I nomi devono essere presenti nelle liste dei server; il confronto non distingue tra maiuscole e minuscole. Se l'immissione automatica dei caratteri è disabilitata nel manager, rimane la selezione manuale. Il nome self potrebbe non essere conosciuto offline: specificare i nomi in modo esplicito. Il comando non modifica account, password, IP, porta e crittografia; valori vuoti senza nome corrente disponibile non cancellano la selezione precedentemente impostata.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. SetARExtParams - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo esempio funziona solo online. Le due righe vuote prendono i nomi attuali; true li salva per accessi ripetuti, SetARStatus(true) abilita la policy di riconnessione automatica. Non è prevista una riconnessione immediata.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. SetARExtParams — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Il secondo esempio seleziona Carattere di esempio solo se questo nome è nel vero GetCharsListForShard. L'array è indicizzato con 0; ToLowerInvariant confronta i nomi senza distinzione tra maiuscole e minuscole. false significa un input riuscito, dopo la configurazione, la riconnessione automatica è abilitata e viene chiamato Disconnect. Sostituisci il nome con il tuo. Se non è presente alcun nome, la connessione viene preservata. La pausa automatica potrebbe ritardare il ritorno fino al ripristino della connessione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetARExtParams - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Il terzo esempio viene avviato da uno script offline in esecuzione. Il frammento di esempio e il carattere di esempio sono specificati esplicitamente; sostituirli con nomi reali. true preserva la selezione, false in SetARStatus disabilita i tentativi automatici, Connect richiede un input. Hai bisogno dei dettagli del tuo account salvato. Connect non aspetta che il mondo sia pronto; Uno script messo in pausa automaticamente non raggiungerà queste righe senza riprendere.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

[Українська](API-UO-UseSkill) · [Русский](RU-API-UO-UseSkill) · [English](EN-API-UO-UseSkill) · [Deutsch](DE-API-UO-UseSkill) · [Français](FR-API-UO-UseSkill) · [Italiano](IT-API-UO-UseSkill) · [Español](ES-API-UO-UseSkill) · [繁體中文](ZH-TW-API-UO-UseSkill) · [日本語](JA-API-UO-UseSkill) · [한국어](KO-API-UO-UseSkill)

# UO.UseSkill

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.UseSkill(object? arg0);
```

Chiede al server di utilizzare l'abilità per nome. Esattamente un parametro: skillName. UO.UseSkill("Hiding") cerca di nascondere il proprio carattere. Se l'abilità necessita di un bersaglio, selezionalo con il mirino del gioco o in anticipo con un comando separato WaitTargetObject.

## Parametri

- `skillName` - Stringa richiesta: il nome inglese esatto dell'abilità, come "Nascondersi", "Anatomia" o "Meditazione". Il caso non è importante; gli spazi e i caratteri di sottolineatura non vengono corretti automaticamente. Il numero dell'abilità, serial, self, la distanza, la notorietà, maxZ e l'attesa non vengono trasferiti qui. [Tutti i nomi](IT-Skill-Catalog).

## Valore restituito

int: 1/true—il cliente ha accettato la richiesta; 0/false - nome sconosciuto o errore locale. Questo non è un successo di abilità, una crescita di abilità o un segno di azione furtiva. Per la lettura furtiva Hidden(). Puoi scrivere se UO.UseSkill("Hiding") { ... } o confrontare con 1/true. Un argomento mancante o aggiuntivo è un errore di chiamata.

## Comportamento

- Forma unica: UO.UseSkill(skillName). Non ci sono parametri secondi o successivi. La ricerca, il target e l'attesa vengono eseguiti da altri comandi.
- Nascondersi e Meditare non richiedono la selezione di un altro oggetto. Non preparare WaitTargetObject per loro: la raffica rimanente potrebbe rispondere alla vista del prossimo outsider.
- L'anatomia utilizza un mirino. Chiama UseSkill("Anatomia") e seleziona il personaggio con il mouse. Per rispondere automaticamente, esegui prima WaitTargetObject, poi UseSkill: in questo modo non perderai la risposta rapida del server.
- UseSkill non crea né cancella la coda di destinazione. Se hai preparato una risposta, cancellala CancelWaitTarget in caso di errore/timeout. Non eseguire altri scenari di avvistamento contemporaneamente.
- Avvelenamento, Provocazione e altre abilità a più fasi richiedono l'elaborazione separata di obiettivi/strumenti aggiuntivi. Un oggetto preselezionato non completa alcuna abilità.
- Il nome nel dizionario non garantisce l'uso senza strumento. L'estrazione mineraria richiede uno strumento; gli incantesimi vengono lanciati da Cast. Le regole e il successo sono determinati dal server.
- Una richiesta accettata viene aggiornata TicksSkill. La squadra non si aspetta furtività, effetti, aumento delle abilità o consumo della coda.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Nascondi tramite Nascondi - script diretto

**Parametri e flusso di esecuzione:**

- Nascondersi è l'unico argomento. UO.Wait(1000) dà tempo per rispondere; Hidden legge il flag ricevuto. Ritornare da 1 da UseSkill non significa che sei scappato.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Anatomia con un target preparato separatamente - funzione script

**Parametri e flusso di esecuzione:**

- L'anatomia è l'unico parametro UseSkill; mobile si riferisce a WaitTargetObject. ASC converte la stringa esadecimale GetSerial in un numero per il controllo dell'intervallo. 1500 — millisecondi di attesa nell'esempio. Infine cancella la coda rimanente; vedere il risultato di Anatomia nel gioco.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Meditazione e osservazione del mana - Lezione di script

**Parametri e flusso di esecuzione:**

- La meditazione viene invocata senza uno scopo. prima di immagazzinare il mana precedente, 2000 è il periodo di osservazione. La crescita del mana può avere altri motivi; Questa non è una prova di meditazione o una promessa di un tasso fisso di recupero.

## Competenze

[Abilità](IT-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

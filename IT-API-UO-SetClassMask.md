[Українська](API-UO-SetClassMask) · [Русский](RU-API-UO-SetClassMask) · [English](EN-API-UO-SetClassMask) · [Deutsch](DE-API-UO-SetClassMask) · [Français](FR-API-UO-SetClassMask) · [Italiano](IT-API-UO-SetClassMask) · [Español](ES-API-UO-SetClassMask) · [繁體中文](ZH-TW-API-UO-SetClassMask) · [日本語](JA-API-UO-SetClassMask) · [한국어](KO-API-UO-SetClassMask)

# UO.SetClassMask

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.SetClassMask(object? arg0, object? arg1);
int UO.SetClassMask(object? arg0, object? arg1, object? arg2);
```

Crea o sostituisce una classe di equipaggiamento personalizzata per classMask in UO.AttackNearest. Scegli un nome e cose graphic/type; i titoli di lavoro incorporati non sono richiesti.

## Parametri

- `name` — Una stringa non vuota con il tuo nome, ad esempio "DTMH", "my_group", "archer_with_shield". Le maiuscole e minuscole non sono importanti, gli spazi attorno ai bordi vengono rimossi. | , ; proibito: questi sono separatori di priorità. any/all/-1 sono riservati per disabilitare il filtro.
- `required` — Uno type, una serie piatta di alternative o una serie di gruppi obbligatori. Ogni gruppo è type o un array piatto. Hai bisogno di almeno una cosa da ciascun gruppo; i gruppi obbligatori vuoti non sono consentiti. Ogni type è una int/stringa numerica/esadecimale 1..65534. Non è accettata la nidificazione più profonda di una serie di gruppi. Queste sono cose graphic, non caratteri serial e non body.
- `forbidden` — Opzionale type o array semplice di tipi illegali. Per impostazione predefinita, non sono presenti articoli proibiti; è consentito anche un array vuoto. Se viene indossato uno di questi oggetti, la regola non corrisponde. Gli stessi confini 1..65534; -1/any non sono accettati qui. È impossibile vietare completamente tutte le alternative a un gruppo obbligatorio.

## Valore restituito

int 1 - la regola è stata controllata e registrata. Un tipo/nome non valido/gruppo richiesto vuoto/incoerenza provoca un errore di script, che può essere rilevato da try/CATCH; resta la regola precedente. Non restituisce serial né trova caratteri e non avvia un attacco.

## Comportamento

- Il nome è un'etichetta personalizzata, non una professione di server. Puoi chiamare la regola DTMH, my_group o qualsiasi altra parola. Il motore non determina le abilità/classi sul server in base al nome del personaggio.
- Se richiesto, un type o un array piatto significa almeno una cosa dall'elenco. Un array di gruppi significa: hai bisogno di almeno una cosa da CIASCUN gruppo. Ad esempio, [cuoio, doghe] richiede pelle E un bastone. Si tratta di un insieme di alternative e non di un obbligo di indossare l'intero guardaroba elencato.
- Qualsiasi oggetto indossato da Proibito esclude il personaggio da questa regola, anche se vengono soddisfatti quelli richiesti. La pelle più una catena vietata non supera la regola della pelle. Altre regole continuano a essere testate.
- Vengono conteggiati solo gli oggetti caricati indossati sugli strati 1..24 ad eccezione dello zaino 21. Il contenuto dello zaino/baule, della montatura 25, del caricatore 26..28 e della sponda 29 non è considerato abbigliamento. Confronta graphic/type; Le cose serial, nome e hue non vengono utilizzate qui.
- L'elenco non corrisponde senza l'attrezzatura adeguata caricata. L'assenza di un articolo proibito nei dati locali non dimostra la sua assenza sul server se il server non ha ancora inviato l'apparecchiatura. Il client non indovina i dati nascosti.
- Le regole appartengono a uno script runtime, comprese le sue funzioni e Include; non vengono trasferiti ad altri lanci indipendenti e non vengono salvati nel profilo. Quando si ricomincia, definirli nuovamente, ad esempio mediante la procedura di configurazione generale. Un SetClassMask ripetuto sostituisce la regola con lo stesso nome, solo dopo che i nuovi dati sono stati completamente verificati.
- Gli array vengono copiati durante la registrazione. La modifica dell'array originale non cambia la regola: ripeti SetClassMask. Le regole di corrispondenza multiple vengono risolte in base all'ordine dei nomi in classMask. Non esistono tabelle standard per l'abbigliamento del server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. DTMH: la tua pelle senza catena - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- DTMH - solo il tuo nome. I valori in myLeather/forbiddenChain sono esempi: sostituisci/integra con il reale graphic del tuo server. Una lista piatta significa OR, non un set completo.

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. I tuoi nomi, le tue cose e l'ordine di attacco: una funzione della sceneggiatura

**Parametri e flusso di esecuzione:**

- DTMH viene selezionato per primo; solo se non ci sono DTMH - pesanti adatti, allora cacciatore. DTMH sulle celle 10 ha la priorità su quelle pesanti sulle celle 2. Per invertire l'ordine, cambiare la riga classMask. Dei due DTMH viene selezionato quello più vicino.
- Gear è una funzione utente completamente ridotta C#, non un comando separato UO. I due array in Gear(leather, staves) formano due gruppi obbligatori. L'aggiunta di una tipologia alla pelle amplia le alternative; non richiede di indossare due articoli in pelle.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var notoriety = "5|6";
    var distance = 12;
    var body = -1;
    var maxZ = 8;
    dynamic nearest = true;
    var color = -1;
    var classMask = "DTMH|тяжёлый|охотник";
    dynamic aliveOnly = true;
    dynamic visibleOnly = true;
    var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
    if (Truth(enemy == 0))
    {
        UO.Print("No matching enemy; no attack sent");
        return null;
    }

    UO.AddObject("selected_enemy", enemy);
    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Set completo di tipi richiesti tramite dichiarazione di variabile - classe di script

**Parametri e flusso di esecuzione:**

- dichiarando la variabile request[1] si creano due elementi con indici 0 e 1. I due gruppi nidificati richiedono torso E arma; piatto [torsoType,weaponType] significherebbe torso O arma.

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
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Cambiare i vestiti secondo la regola prima del prossimo attacco - copione diretto

**Parametri e flusso di esecuzione:**

- La nuova registrazione sostituisce una copia della regola. Il vecchio nome rimane lo stesso, quindi non è necessario riscrivere la riga di priorità.

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

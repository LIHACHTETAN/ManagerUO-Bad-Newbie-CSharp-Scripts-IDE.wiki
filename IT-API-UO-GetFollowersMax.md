[Українська](API-UO-GetFollowersMax) · [Русский](RU-API-UO-GetFollowersMax) · [English](EN-API-UO-GetFollowersMax) · [Deutsch](DE-API-UO-GetFollowersMax) · [Français](FR-API-UO-GetFollowersMax) · [Italiano](IT-API-UO-GetFollowersMax) · [Español](ES-API-UO-GetFollowersMax) · [繁體中文](ZH-TW-API-UO-GetFollowersMax) · [日本語](JA-API-UO-GetFollowersMax) · [한국어](KO-API-UO-GetFollowersMax)

# UO.GetFollowersMax

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetFollowersMax();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot massimi di controllo degli animali domestici.

## Parametri

Non ci sono parametri.

## Valore restituito

int - slot massimi per il controllo degli animali domestici, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

## Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FollowersMax se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsMax/FollowersMax riporta il limite totale di slot consentito dal server dallo stato type >= 3, non gli slot liberi. Potrebbero esserci più slot occupati rispetto al limite. Considera la capacità libera come corrente massima, sostituendo il risultato negativo con 0. La squadra non rilascia nulla, non doma né invoca nulla.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.Followers();
var maximum = UO.GetFollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetFollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Controllo di riutilizzo per creature con costi diversi - classe dello scenario

**Parametri e flusso di esecuzione:**

- CanAddFollower è un helper utente completamente dichiarato, non un nuovo comando UO. Restituisce 1/true se c'è un limite di cache sufficiente, altrimenti 0/false. Il parametro extraSlots è il costo della creatura che viene AGGIUNTA, non il suo type/ID. 2 - esempio; La funzione non doma né evoca. Il controllo deve essere ripetuto immediatamente prima dell'azione.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetFollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

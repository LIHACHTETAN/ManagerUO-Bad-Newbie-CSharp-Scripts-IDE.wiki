[Українська](API-UO-FindMobile) · [Русский](RU-API-UO-FindMobile) · [English](EN-API-UO-FindMobile) · [Deutsch](DE-API-UO-FindMobile) · [Français](FR-API-UO-FindMobile) · [Italiano](IT-API-UO-FindMobile) · [Español](ES-API-UO-FindMobile) · [繁體中文](ZH-TW-API-UO-FindMobile) · [日本語](JA-API-UO-FindMobile) · [한국어](KO-API-UO-FindMobile)

# UO.FindMobile

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Trova il personaggio/creatura caricato più vicino utilizzando filtri di stringhe congiunte. Escluso il giocatore stesso.

## Parametri

- `stateFilter` - Di solito tutti/vivi/morti; opzionale. Tutti gli argomenti nell'implementazione sono stringhe di filtro, quindi è accettabile combinare più parole in un unico argomento.
- `rangeFilter` - Tipicamente tutto / vicino (0..4) / medio (5..9) / lontano (da 10 al raggio totale). Il raggio numerico non è accettato in questa posizione; il limite complessivo cambia attraverso UO.FindDistance(value).
- `verticalFilter` - tutto / sopra / sotto. sopra: candidato.Z > self.Z, sotto: candidato.Z < self.Z. Questo non è un pavimento o una tolleranza numerica Z.
- `directionOrKind` — La quarta posizione del modulo con quattro argomenti: tutti, nord/sud/est/ovest o umano/npc/mob. Può essere una stringa composta.
- `directionFilter` — La quarta posizione del modulo con cinque argomenti: tutto o il confronto X/Y nord/sud/est/ovest. Questa è la posizione relativa a self, non la direzione della visuale.
- `kindFilter` - Quinta posizione: all/human/npc/mob. l'umano include corpi maschili e femminili: 0x0190 - umano maschio, 0x0191 - umano femminile, così come i corpi standard di elfo/gargoyle e fantasma. Elenco completo: umano. npc - IsNpc e umano; mob - IsNpc e NON umano. Le parole mostro e femmina non sono accettate.

## Valore restituito

int: serial di uno mobile, o 0 se non ci sono corrispondenze. Non è una quantità, non un array, non type e non bool. Controllo trovato != 0 indica la presenza del risultato; confronto trovato == true non è valido in C#: int non è paragonabile a bool.

## Comportamento

- Si applica agli argomenti da UO.FindMobile: da 0 a 5. Gli argomenti sulla coda mancanti sono tutti. Ogni argomento può contenere una o più parole separate da spazio, tabulazione, virgola, punto e virgola, | o +. Tutte le condizioni sono combinate tramite AND; simbolo | non significa OR qui.
- La ricerca considera solo i cellulari scaricati, esclude self e limita la distanza al massimo (1, UO.FindDistance()). La distanza viene misurata secondo la regola max(abs(dx), abs(dy)); un quadrato diagonale conta come uno. Per gli oggetti in movimento, la distanza può tenere conto della coda di passi e i confronti X/Y/Z leggono le coordinate attuali.
- Si seleziona quello più vicino tra quelli idonei; a uguale distanza - più piccolo serial. Restituisce int serial o 0 anziché true/false, conteggio o matrice.
- UO.FindMobile non modifica FindItem/FindCount/GetFoundItems, non si applica Ignore e UO.FindVertical e non controlla la visibilità, la transitabilità o la linea di vista. Non sposta, prende di mira o carica oggetti remoti.
- I raggi numerici/Z/direzioni, le parole mostro, nord-est, nord-ovest, sud-est, sud-ovest non sono filtri. Una parola sconosciuta provoca un errore durante il controllo di un candidato; in assenza di candidati la presente sezione potrebbe non essere eseguita. Per un'area diagonale, combina nord-est, ecc.; per la verifica numerica, utilizzare le proprietà degli oggetti trovati o UO.GetMobiles().

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Cerca e controlla il risultato: script diretto

**Parametri e flusso di esecuzione:**

- Superato tutto, tutto, sopra: l'altezza dell'oggetto è strettamente maggiore della Z del personaggio. Z uguale non è adatto.
- 0 viene elaborato prima che le proprietà vengano lette. Print mostra ID, nome e altezze; non viene attivata alcuna azione di gioco.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Combinazione di condizioni con raggio temporale - funzione script

**Parametri e flusso di esecuzione:**

- 18—limite esterno; vivo, vicino, tutto, tutto, la folla stabilisce condizioni cooperative. vicino rimane l'intervallo fino a 4, medio - 5..9, lontano - da 10.
- Infine restituisce il raggio precedente in caso di completamento normale o di errore gestito. Lo script non espande il caricamento del mondo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione completa per filtro composito - Classe Script

**Parametri e flusso di esecuzione:**

- La stringa "nord-est" viene passata all'helper. Queste sono diverse condizioni di una richiesta e non una ricerca sequenziale di obiettivi diversi.
- FindAndDescribe è dichiarato nella sua interezza. Restituisce ID/0 senza modificare il bersaglio o il carattere.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Trova la creatura e controlla separatamente la distanza esatta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- vivo/tutti/tutti/tutti/mob - cinque posizioni supportate. La distanza 2 viene controllata dopo aver ottenuto il risultato più vicino.
- Tale script non controlla il percorso verso la creatura e non inizia a muoversi.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

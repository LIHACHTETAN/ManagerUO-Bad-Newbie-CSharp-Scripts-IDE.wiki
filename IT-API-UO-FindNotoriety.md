[Українська](API-UO-FindNotoriety) · [Русский](RU-API-UO-FindNotoriety) · [English](EN-API-UO-FindNotoriety) · [Deutsch](DE-API-UO-FindNotoriety) · [Français](FR-API-UO-FindNotoriety) · [Italiano](IT-API-UO-FindNotoriety) · [Español](ES-API-UO-FindNotoriety) · [繁體中文](ZH-TW-API-UO-FindNotoriety) · [日本語](JA-API-UO-FindNotoriety) · [한국어](KO-API-UO-FindNotoriety)

# UO.FindNotoriety

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Cerca un altro mobile uno per uno body/type e notorietà consentita. Adatto quando serve un certo tipo di carattere con l'atteggiamento giusto; le forme avanzate ti consentono di vincolare raggio, altezza e hue. Questa è solo una selezione di oggetti, non un attacco.

## Parametri

- `type` — Un corpo numerico graphic o stringa esadecimale; non serial, non type dell'oggetto indossato e non dell'array. 0x0190 (400) - maschio umano, 0x0191 (401) - femmina umana; Questi sono filtri di precisione diversi. I due body richiedono chiamate separate oppure GetMobiles con maschera. -1 o 0xFFFF - qualsiasi corpo.
- `notoriety` — Stato della relazione con il personaggio ricevuto dal server: 0 — sconosciuto, 1 — Innocente, 2 — Alleato, 3 — Grigio, 4 — Criminale, 5 — Nemico, 6 — Assassino, 7 - Invulnerabile. Il numero indica uno stato; "5|6" o un array di numeri - uno qualsiasi dei precedenti. Non è il colore dei vestiti o la classe. Un numero negativo (di solito -1), 0xFFFF, "qualsiasi", una stringa vuota o un array vuoto disabilitano separatamente questo filtro. Una stringa non valida senza numeri validi non trova nessuno. L'ordine degli stati non stabilisce la priorità. Il filtro 5 seleziona il nemico invece di selezionare automaticamente qualsiasi NPC/mostro; i valori effettivi dipendono dal server. Più valori vengono combinati come OR: il numero 5, la stringa "5|6" o un array semplice di numeri/stringhe numeriche. È possibile combinare array flat e argomenti individuali. L’ordine dei valori non dà priorità. Sono esclusi i token non numerici; una maschera completamente errata non trova nulla. Gli array nidificati non sono numeri e vengono ignorati come elementi non validi; le maschere multidimensionali non sono supportate. Caratteristica della forma numerica a due argomenti: solo un codice negativo disabilita il filtro, il numerico 0xFFFF è considerato un codice letterale e solitamente non trova nessuno.
- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `nearest` - false/0 default: prima corrispondenza nell'ordine di enumerazione mondiale, nessuna garanzia di ID più vicino o più piccolo. true/1: più vicino, se uguale, più piccolo serial.
- `maxZ` — Massimi addominali (Z del bersaglio - Z del proprio personaggio), inclusi, in unità Z del mondo. Questo non è il numero di piani o di celle X/Y. maxZ=4 con il giocatore Z 10 consente il bersaglio Z 6..14; 0 richiede esattamente la stessa altezza. Per impostazione predefinita/per un numero negativo, viene preso UO.FindVertical(). Sulle scale, una Z uguale può eliminare il bersaglio desiderato. Anche una piccola differenza in Z non dimostra l'accessibilità del pavimento.
- `color` — Tonalità di mobile stesso: int o stringa numerica/esadecimale. Numero negativo (-1 per impostazione predefinita) e 0xFFFF - qualsiasi hue; 0 è esattamente hue 0 e non un valore qualsiasi. Non il colore della striscia della notorietà o la tonalità dei vestiti. Questo parametro non controlla il colore del capo indossato.
- `container` - Assente per impostazione predefinita: mondo. Quando specificati, ground/"ground"/UO.Ground(), i numeri 0/1 e -1/"my" sono accettabili come designazioni di mondo compatibili in questo particolare comando. Un contenitore serial o "backpack" esplicito restituisce 0: non ci sono cellulari all'interno del contenitore. Non aggiunge la ricerca di cose.

## Valore restituito

int - serial del mobile selezionato o 0 se non ce n'è uno adatto. Questo è ID, non graphic/type, il numero di oggetti trovati o true/false: usa if (found != 0) { ... }, not find == true. Un ID trovato può essere passato a UO.AddObject, UO.Attack o UO.Follow, ma ogni azione di gioco viene chiamata separatamente.

## Comportamento

- La ricerca legge solo i cellulari già scaricati dal client; sono esclusi i record distrutti e Ignore. La chiamata stessa non apre la destinazione, non attacca, non raggiunge la destinazione e non richiede oggetti remoti dal server.
- La distanza è geometrica max(abs(dx),abs(dy)), non la lunghezza del percorso. La vicinanza non garantisce l'assenza di un muro o l'accessibilità ad un altro piano. Le condizioni possono cambiare al momento della restituzione.
- La vita, la furtività e la linea di vista non vengono controllate automaticamente. Se sono importanti, usa GetMobiles con aliveOnly/visibleOnly o i tuoi controlli. Avere un server con lo stato Nemico non rende idoneo alcun NPC.
- Da 2 a 7 argomenti. Per trasmettere maxZ è necessario specificare la distanza precedente e quella più vicina. Per una maggiore notorietà in questo comando, utilizzare una singola maschera "5|6" o un array piatto nel secondo argomento; il terzo argomento è la distanza, non il secondo status.
- Un'importante differenza nella forma: due argomenti con notorietà NUMERICA chiamano bridge.FindNotoriety, scartando il vecchio FindItem/FindCount/GetFoundItems e registrando tutte le corrispondenze. Due argomenti STRINGA/ARARIO, così come qualsiasi forma con argomenti 3..7, restituiscono solo ID, mantenendo gli stessi campi Trova*. Non leggere FindCount come risultato di una query estesa.
- Tutte le forme escludono self e Ignore, usa il limite Z; filtri live/visibili e nessuna linea di vista. Nessuna corrispondenza ritorna 0. type/distance/maxZ/color illeggibile causa un errore di conversione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Conta uomini e donne con reputazione nemica - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0x0190 (400) è un corpo umano maschile, 0x0191 (401) è un corpo umano femminile. 5 - Nemico. Ogni chiamata riceve UNO body; la stringa 0x0190|0x0191 non è supportata in questa posizione. Vengono utilizzati gli attuali FindDistance/FindVertical.
- Dopo la seconda chiamata, FindItem/FindCount/GetFoundItems si riferiscono solo ai corpi femminili; la prima quantità viene memorizzata in menCount. L'uomo/donna restituito è il primo serial o 0, non il numero. Nel risultato può essere incluso anche NPC con tali organismi; i fantasmi e le altre razze non sono inclusi in questi due body.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

### 2. Il più vicino dei due stati con altezza limitata: funzione script

**Parametri e flusso di esecuzione:**

- -1 nel primo parametro — qualsiasi organismo; -1 nel sesto - qualsiasi hue. ground - pace. FindCount non è stato aggiornato da questo modulo; uso trovato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Matrice di stati nel secondo parametro: classe di scenario

**Parametri e flusso di esecuzione:**

- L'array contiene due codici. Gli argomenti di coda mancanti indicano il raggio corrente/Z, il più vicino=false e qualsiasi hue. Questa non è la voce UO.FindNotoriety(type,5,6): lì 6 sarebbe il raggio.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

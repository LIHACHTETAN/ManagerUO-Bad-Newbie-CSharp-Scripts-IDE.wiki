[Українська](API-UO-SetBadObject) · [Русский](RU-API-UO-SetBadObject) · [English](EN-API-UO-SetBadObject) · [Deutsch](DE-API-UO-SetBadObject) · [Français](FR-API-UO-SetBadObject) · [Italiano](IT-API-UO-SetBadObject) · [Español](ES-API-UO-SetBadObject) · [繁體中文](ZH-TW-API-UO-SetBadObject) · [日本語](JA-API-UO-SetBadObject) · [한국어](KO-API-UO-SetBadObject)

# UO.SetBadObject

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

Esclude dai seguenti percorsi e interroga i percorsi delle celle attorno agli oggetti del mondo caricati selezionati da graphic e hue.

## Parametri

- `ObjType` - Grafico/type dell'articolo, 0..65535. 0xFFFF o -1 consente qualsiasi tipo. Questa non è un'istanza specifica di serial.
- `Color` — Tonalità dell'oggetto, 0..65535. 0xFFFF o -1 consente qualsiasi colore; 0 significa esattamente hue 0.
- `Radius` — Raggio nelle celle, 0..255 compreso. 0 esclude una cella articolo. R esclude il quadrato max(abs(dx),abs(dy)) <= R attorno ad esso, comprese le celle diagonali.

## Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

## Comportamento

- I parametri sono obbligatori. Un intervallo inappropriato provoca un errore di script anziché il troncamento silenzioso del numero.
- Le regole vengono accumulate nel runtime corrente. Le regole di corrispondenza vengono combinate: il raggio più grande viene applicato a un elemento. ClearBadObjectList rimuove tutte queste regole.
- Vengono presi in considerazione gli elementi dinamici caricati con Container=0, comprese le porte accessibili al client. Gli elementi all'interno dei contenitori, NPC e le statistiche della mappa non vengono selezionati da questo filtro. Per i caratteri utilizzare avoidMobiles, per le singole celle utilizzare SetBadLocation.
- Quando avvii MoveXY/NewMoveXY/MoveXYZ/PMove o GetPathArray/GetPathArray3D, viene creata un'istantanea delle regole e delle posizioni degli elementi. Ulteriori modifiche al mondo e all'elenco non modificano questa istantanea; un nuovo lancio riceve nuovi dati.
- Il filtro non invia nulla al server, non forza il caricamento del contenuto nel contenitore chiuso e non modifica lo spostamento manuale. Le regole X/Y non hanno un limite Z separato.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Ignora oggetti di un certo tipo: script diretto

**Parametri e flusso di esecuzione:**

- ObjType=0x398C - esempio graphic: sostituisci con il tipo di ostacolo presente sul tuo server. Color=0xFFFF seleziona qualsiasi colore; Raggio=1 elimina un quadrato 3×3 attorno a ciascun oggetto corrispondente.
- NewMoveXY va cinque celle verso est, con X/Y esatto, a piedi, senza richiamata e con timeout=5000 ms. ok=1 significa raggiungere l'obiettivo; 0 non conferma il bypass.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

### 2. Controlla il percorso con il colore esatto senza movimento - funzione script

**Parametri e flusso di esecuzione:**

- Colore=0x0044 seleziona solo hue e Raggio=0 esclude solo la cella occupata dall'elemento. ClearBadObjectList rimuove le precedenti regole di tipo e colore.
- GetPathArray restituisce le voci [x,y,z], inclusa l'origine. Un array vuoto significa che non esiste un percorso completo dati i vincoli attuali. Il personaggio rimane al suo posto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Escludi temporaneamente celle di qualsiasi oggetto nel mondo - classe di script

**Parametri e flusso di esecuzione:**

- ObjType=-1 e Color=-1 sono entrambi caratteri jolly. Raggio=0 esclude le celle di tutti gli oggetti del mondo caricati, ma non NPC o il contenuto delle borse.
- La pulizia si applica alle richieste future. Il percorso già ricevuto viene salvato; si tratta di una serie di coordinate, non del percorso attivo.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

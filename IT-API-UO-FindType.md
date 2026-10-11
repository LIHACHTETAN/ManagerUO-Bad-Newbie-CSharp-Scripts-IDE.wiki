[Українська](API-UO-FindType) · [Русский](RU-API-UO-FindType) · [English](EN-API-UO-FindType) · [Deutsch](DE-API-UO-FindType) · [Français](FR-API-UO-FindType) · [Italiano](IT-API-UO-FindType) · [Español](ES-API-UO-FindType) · [繁體中文](ZH-TW-API-UO-FindType) · [日本語](JA-API-UO-FindType) · [한국어](KO-API-UO-FindType)

# UO.FindType

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.FindType(object? arg0);
string UO.FindType(object? arg0, object? arg1);
string UO.FindType(object? arg0, object? arg1, object? arg2);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
```

Cerca tra oggetti e personaggi già scaricati dal client. Puoi effettuare la ricerca per tipologia, colore, contenitore, distanza e filtri aggiuntivi. Il risultato è la stringa esadecimale serial dell'oggetto selezionato; una stringa vuota indica nessuna corrispondenza. Il comando stesso non apre i contenitori, non raccoglie oggetti e non attacca il bersaglio trovato.

## Parametri

- `type` - Un elemento graphic o carattere body: numero intero o stringa numerica. 0x0EED - oro; 0x0190 (400) - maschio umano; 0x0191 (401) - donna umana. Uno type 0x0190 non include 0x0191. Per elencare i caratteri di entrambi i sessi, usa GetMobiles con body="0x0190|0x0191"; la maschera non viene passata a questo singolo argomento FindType. Un valore negativo o 0xFFFF cancella il filtro del tipo.
- `color` - Tonalità/colore: intero o stringa numerica. -1 o 0xFFFF significa qualsiasi colore; 0 - in particolare hue 0. Caratteristica della forma a due argomenti: le righe "ground", "backpack", "my" nella seconda posizione selezionano l'area di ricerca invece del colore. "my" abilita il bypass dei sottocontenitori caricati.
- `container` - Area di ricerca: "ground" - il mondo, "backpack" - il livello più alto del tuo zaino, "my" - uno zaino con sottocontenitori caricati in forma breve; Puoi anche passare serial del contenitore o il nome salvato dell'oggetto. I contenitori non si aprono automaticamente. Le forme estese 7–14 degli argomenti ripetono il contenuto diretto del contenitore specificato e non hanno un flag ricorsivo.
- `range` — Il quarto argomento della forma a quattro argomenti: distanza nelle celle. Un valore negativo utilizza l'impostazione generale FindDistance; 0 lascia solo le corrispondenze sulla stessa cella. Per un articolo in un contenitore, viene presa in considerazione la posizione del contenitore nel mondo.
- `distance` — Distanza nelle celle nella posizione 4 sotto forma di cinque argomenti. -1 utilizza FindDistance; il numero 0 e superiore imposta un limite esplicito. Questo è il raggio di ricerca, non la lunghezza del percorso.
- `recursive` - SOLO il quinto argomento sotto forma di cinque argomenti: 1/true - cerca anche nei sottocontenitori caricati, 0/false - solo il livello superiore. Questa non è notorietà. Passando alla forma a sei argomenti cambia il significato della posizione 5.
- `notoriety` — Posizione di 5 nelle forme argomentative 6–14. Reputazione del personaggio: 0 sconosciuto, 1 innocente, 2 alleato, 3 attaccabile, 4 criminale, 5 nemico, 6 assassino, 7 invulnerabile. Puoi passare un numero, la stringa "3|6" o un array di valori. -1, 0xFFFF o "qualsiasi" disabilita il filtro. Quando il filtro è attivo gli articoli vengono esclusi: non hanno notorietà.
- `nearest` - Posizione 6: 1/true - seleziona il carattere adatto più vicino e nella forma estesa 7–14 - il candidato più vicino di qualsiasi tipo consentito; se la distanza è uguale, viene utilizzato serial. 0/false preserva l'ordine di ricerca. Nella forma a sei argomenti, quando si procede alla ricerca degli elementi viene utilizzato il normale ordine di ricerca degli elementi.
- `maxZ` - Posizione 7: massimo dislivello assoluto in Z con proprio carattere. 0 - stessa altezza; -1 prende FindVertical. Per gli articoli all'interno di un contenitore, viene controllata l'altezza del contenitore. Questo non è un numero di piano.
- `mobileOnly` — Posizione 8: 1/true — lascia solo personaggi e mob; 0/false - consente anche gli oggetti. Se non ci sono argomenti, false.
- `itemOnly` — Posizione 9: 1/true — lascia solo oggetti; 0/false - consente anche i caratteri. Se mancante, false. Contemporaneamente mobileOnly=true e itemOnly=true danno un risultato vuoto.
- `includeIgnored` — Posizione 10: 1/true — consente oggetti da IgnoreList; 0/false - escludili. L'impostazione predefinita è false. Il comando IgnoreList in sé non cambia.
- `includeSelf` — Posizione 11: 1/true — consenti il ​​tuo personaggio tra i candidati mobile; 0/false - escludi. L'impostazione predefinita è false. Non influisce sugli articoli.
- `aliveOnly` - Posizione 12: 1/true - esclude i caratteri morti; 0/false - consente entrambi gli stati. L'impostazione predefinita è false. Questo filtro non controlla lo stato dell'articolo.
- `visibleOnly` - Posizione 13: 1/true - richiede controllo positivo IsVisible; 0/false - non utilizzarlo. L'impostazione predefinita è false. Il comando funziona ancora solo con oggetti noti al client.
- `nameMask` — Posizione 14: parte testuale del nome, senza distinzione tra maiuscole e minuscole. La stringa "orc|troll" consente entrambe le corrispondenze; i delimitatori possono anche essere virgole e punti e virgola. Una stringa vuota, "qualsiasi" o "-1" rimuove il filtro. Questa è una ricerca di sottostringhe, non un'espressione regolare o una maschera con *. Se manca l'argomento, il filtro è disabilitato.

## Valore restituito

string: ad esempio "0x40001234". Se non viene trovato nulla - "". Controlla il risultato confrontandolo con una stringa vuota. Non confonderlo con il numero di oggetti trovati o il numero di passaggi per raggiungerli.

## Comportamento

- Esistono moduli con argomenti 1–14, ma questa non è una firma lunga con parametri omessi arbitrariamente. Seleziona la riga di sintassi esatta; gli argomenti vengono passati in modo posizionale.
- I moduli 1–5 utilizzano la ricerca normale e aggiornano FindItem/FindCount/ elenco dei risultati. Per i moduli 6–14, utilizzare direttamente la stringa restituita: il filtraggio dei caratteri viene eseguito in modo separato e non promette di aggiornare questi valori condivisi.
- Per le forme brevi, per impostazione predefinita la ricerca è nel mondo, qualsiasi colore, distanza FindDistance, senza ricorsione. La stringa "my" è una forma abbreviata speciale per uno zaino con sottocontenitori.
- La forma a sei argomenti cerca innanzitutto un carattere corrispondente; In assenza di un filtro di notorietà e di un personaggio adatto, è possibile la ricerca di oggetti. I moduli 7–14 combinano i candidati risolti e applicano filtri aggiuntivi.
- Particolarmente importante è la modifica del numero degli argomenti da cinque a sei: il ricorsivo viene sostituito dalla notorietà e il più vicino diventa il sesto argomento. Il valore 1 nella posizione 5 significa quindi attraversamento innocente, non ricorsivo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Trova l'oro nel livello più alto dello zaino ed elabora la mancanza di risultato - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 1: type=0x0EED - alla ricerca dell'oro.
- 2: colore=-1 — qualsiasi hue.
- 3: container="backpack" - solo il contenuto diretto del tuo zaino.
- l'oro riceve la stringa serial. Il segno gold="" separa l'oggetto mancante dall'oggetto trovato. Info(oro) visualizza le informazioni; l'oro non si muove.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Cerca ricorsivamente un oggetto nelle borse dello zaino caricate - funzione script

**Parametri e flusso di esecuzione:**

- 1: wantedType contiene graphic 0x0EED.
- 2: -1 rimuove il filtro colorato.
- 3: "backpack" seleziona il contenitore root.
- 4: -1 utilizza la corrente FindDistance.
- 5: ricorsivo=1 abilita l'attraversamento dei sottocontenitori; questa è una forma a cinque argomenti. Il contenuto di un bagaglio chiuso che il server non ha ancora inviato non viene caricato in questo modo.
- AddObject salva il serial trovato con il nome find_gold solo dopo aver controllato il risultato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Trova il personaggio più vicino con una delle due reputazioni: classe dello scenario

**Parametri e flusso di esecuzione:**

- 1: body=-1 consente qualsiasi body.
- 2: color=-1 consente qualsiasi colore.
- 3: "ground" significa oggetti del mondo caricati.
- 4: raggio=10 limita la distanza a dieci celle.
- 5: reputazione="3|6" - attaccabile o assassino. È notorietà, non ricorsiva.
- 6: neighbor=1 ti chiede di scegliere quello più vicino. Il filtro reputazione esclude gli articoli. L'esempio mostra solo informazioni e non attacca il bersaglio.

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Tutti i quattordici parametri: un mob visibile dal vivo con un nome adatto - script diretto

**Parametri e flusso di esecuzione:**

- 1 body=-1 e 2 hue=-1 non limitano il tipo e il colore.
- 3 scope="ground" - cerca nel mondo; 4 raggio=5 - non più di cinque celle.
- 5 reputazione=-1 consente qualsiasi notorietà; 6 più vicino=1 seleziona quello più vicino.
- 7 maxZ=16 consente dislivelli assoluti fino a 16 unità.
- 8 mobileOnly=1 esclude gli articoli; 9 itemOnly=0 non proibisce i mob.
- 10 includeIgnored=0 mantiene l'effetto di IgnoreList.
- 11 includeSelf=0 esclude il tuo personaggio.
- 12 aliveOnly=1 e 13 visibleOnly=1 lasciano in vita i candidati visibili.
- 14names="orc|troll" richiede la sottostringa orc o troll in un nome già noto al client. Tutti i filtri devono essere eseguiti contemporaneamente.

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Forma abbreviata di ricerca nello zaino: funzione script

**Parametri e flusso di esecuzione:**

- 1 wantedType=0x0EED è oro.
- 2 "my" è una stringa speciale con forma a due argomenti: seleziona uno zaino, include la ricorsione e qualsiasi colore. Qui il secondo argomento non è hue.
- Per il livello più alto, invece di "my", passa "backpack"; per il mondo - "ground". Il numero in seconda posizione, invece, sarà un filtro colorato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

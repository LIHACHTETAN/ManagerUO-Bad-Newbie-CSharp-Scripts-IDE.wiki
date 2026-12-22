# Comandi UO 8

<a name="entry-api-uo-findtype"></a>

[Українська](UO-Commands-09#entry-api-uo-findtype) · [Русский](RU-UO-Commands-09#entry-api-uo-findtype) · [English](EN-UO-Commands-07#entry-api-uo-findtype) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findtype) · [Français](FR-UO-Commands-08#entry-api-uo-findtype) · [Italiano](IT-UO-Commands-08#entry-api-uo-findtype) · [Español](ES-UO-Commands-08#entry-api-uo-findtype) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findtype) · [日本語](JA-UO-Commands-08#entry-api-uo-findtype) · [한국어](KO-UO-Commands-08#entry-api-uo-findtype)

<a name="entry-api-uo-findtype-uofindtype"></a>
## UO.FindType

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-findtype-firme-c"></a>
### Firme C

```csharp
string UO.FindType(object? @type);
string UO.FindType(object? @type, object? color);
string UO.FindType(object? @type, object? color, object? container);
string UO.FindType(object? @type, object? color, object? container, object? range);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? recursive);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly, object? visibleOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly, object? visibleOnly, object? nameMask);
```

Cerca tra oggetti e personaggi già scaricati dal client. Puoi effettuare la ricerca per tipologia, colore, contenitore, distanza e filtri aggiuntivi. Il risultato è la stringa esadecimale serial dell'oggetto selezionato; una stringa vuota indica nessuna corrispondenza. Il comando stesso non apre i contenitori, non raccoglie oggetti e non attacca il bersaglio trovato.

<a name="entry-api-uo-findtype-parametri"></a>
### Parametri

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

<a name="entry-api-uo-findtype-valore-restituito"></a>
### Valore restituito

string: ad esempio "0x40001234". Se non viene trovato nulla - "". Controlla il risultato confrontandolo con una stringa vuota. Non confonderlo con il numero di oggetti trovati o il numero di passaggi per raggiungerli.

<a name="entry-api-uo-findtype-comportamento"></a>
### Comportamento

- Esistono moduli con argomenti 1–14, ma questa non è una firma lunga con parametri omessi arbitrariamente. Seleziona la riga di sintassi esatta; gli argomenti vengono passati in modo posizionale.
- I moduli 1–5 utilizzano la ricerca normale e aggiornano FindItem/FindCount/ elenco dei risultati. Per i moduli 6–14, utilizzare direttamente la stringa restituita: il filtraggio dei caratteri viene eseguito in modo separato e non promette di aggiornare questi valori condivisi.
- Per le forme brevi, per impostazione predefinita la ricerca è nel mondo, qualsiasi colore, distanza FindDistance, senza ricorsione. La stringa "my" è una forma abbreviata speciale per uno zaino con sottocontenitori.
- La forma a sei argomenti cerca innanzitutto un carattere corrispondente; In assenza di un filtro di notorietà e di un personaggio adatto, è possibile la ricerca di oggetti. I moduli 7–14 combinano i candidati risolti e applicano filtri aggiuntivi.
- Particolarmente importante è la modifica del numero degli argomenti da cinque a sei: il ricorsivo viene sostituito dalla notorietà e il più vicino diventa il sesto argomento. Il valore 1 nella posizione 5 significa quindi attraversamento innocente, non ricorsivo.

<a name="entry-api-uo-findtype-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-findtype-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="entry-api-uo-findtype-1-trova-loro-nel-livello-più-alto-dello-zaino-ed-elabora-la-mancanza-di-risultato---sceneggiatura-diretta"></a>
#### 1. Trova l'oro nel livello più alto dello zaino ed elabora la mancanza di risultato - sceneggiatura diretta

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

<a name="entry-api-uo-findtype-2-cerca-ricorsivamente-un-oggetto-nelle-borse-dello-zaino-caricate---funzione-script"></a>
#### 2. Cerca ricorsivamente un oggetto nelle borse dello zaino caricate - funzione script

**Parametri e flusso di esecuzione:**

- 1: wantedType contiene graphic 0x0EED.
- 2: -1 rimuove il filtro colorato.
- 3: "backpack" seleziona il contenitore root.
- 4: -1 utilizza la corrente FindDistance.
- 5: ricorsivo=1 abilita l'attraversamento dei sottocontenitori; questa è una forma a cinque argomenti. Il contenuto di un bagaglio chiuso che il server non ha ancora inviato non viene caricato in questo modo.
- AddObject salva il serial trovato con il nome find_gold solo dopo aver controllato il risultato.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findtype-3-trova-il-personaggio-più-vicino-con-una-delle-due-reputazioni-classe-dello-scenario"></a>
#### 3. Trova il personaggio più vicino con una delle due reputazioni: classe dello scenario

**Parametri e flusso di esecuzione:**

- 1: body=-1 consente qualsiasi body.
- 2: color=-1 consente qualsiasi colore.
- 3: "ground" significa oggetti del mondo caricati.
- 4: raggio=10 limita la distanza a dieci celle.
- 5: reputazione="3|6" - attaccabile o assassino. È notorietà, non ricorsiva.
- 6: neighbor=1 ti chiede di scegliere quello più vicino. Il filtro reputazione esclude gli articoli. L'esempio mostra solo informazioni e non attacca il bersaglio.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<a name="entry-api-uo-findtype-4-tutti-i-quattordici-parametri-un-mob-visibile-dal-vivo-con-un-nome-adatto---script-diretto"></a>
#### 4. Tutti i quattordici parametri: un mob visibile dal vivo con un nome adatto - script diretto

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

<a name="entry-api-uo-findtype-5-forma-abbreviata-di-ricerca-nello-zaino-funzione-script"></a>
#### 5. Forma abbreviata di ricerca nello zaino: funzione script

**Parametri e flusso di esecuzione:**

- 1 wantedType=0x0EED è oro.
- 2 "my" è una stringa speciale con forma a due argomenti: seleziona uno zaino, include la ricorsione e qualsiasi colore. Qui il secondo argomento non è hue.
- Per il livello più alto, invece di "my", passa "backpack"; per il mondo - "ground". Il numero in seconda posizione, invece, sarà un filtro colorato.

```csharp
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findtype-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-findtype-uofindtypetype--uofindtypeany"></a>
#### `UO.FindType(type)` — `UO.FindType(Any)`

**Parametri:** `type` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-0#helper-0bcf4904598b7439).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-8#helper-8df9db3f1df05390): `FindType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type)

            => FindType(ResolveType(type));
```

<a name="entry-api-uo-findtype-uofindtypetype-color--uofindtypeanyany"></a>
#### `UO.FindType(type, color)` — `UO.FindType(Any,Any)`

**Parametri:** `type` (Any), `color` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-7#helper-7de8216d2a645787).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](IT-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(color)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color)

        {

            if (color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))

            {

                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));

            }



            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);

        }
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container--uofindtypeanyanyany"></a>
#### `UO.FindType(type, color, container)` — `UO.FindType(Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-8#helper-8060738c230a8785).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-2#helper-2ab81841a345092b): `FindType(type, color, container, new InjectionValue(-1))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)

            => FindType(type, color, container, new InjectionValue(-1));
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-range--uofindtypeanyanyanyany"></a>
#### `UO.FindType(type, color, container, range)` — `UO.FindType(Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `range` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-2#helper-2ab81841a345092b).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](IT-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)

        {

            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);

            else

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);

        }
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-recursive--uofindtypeanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, recursive)` — `UO.FindType(Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `recursive` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](IT-Runtime-Helpers-B#helper-b1b92b1fab6922d0).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](IT-Runtime-Helpers-5#helper-5bf18893f49e3e3e): `FindType(values[0], values[1], values[2], values[3], values[4])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest--uofindtypeanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest)` — `UO.FindType(Any,Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](IT-Runtime-Helpers-7#helper-79ad20afd9049d96).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](IT-Runtime-Helpers-D#helper-d2dcfa8f8037ede2): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz--uofindtypeanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](IT-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](IT-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly--uofindtypeanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](IT-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](IT-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly--uofindtypeanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](IT-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](IT-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored--uofindtypeanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](IT-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](IT-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself--uofindtypeanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](IT-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](IT-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly--uofindtypeanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](IT-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](IT-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly-visibleonly--uofindtypeanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](IT-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](IT-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly-visibleonly-namemask--uofindtypeanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, nameMask)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any), `nameMask` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](IT-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](IT-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findtypeex"></a>

[Українська](UO-Commands-09#entry-api-uo-findtypeex) · [Русский](RU-UO-Commands-09#entry-api-uo-findtypeex) · [English](EN-UO-Commands-07#entry-api-uo-findtypeex) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findtypeex) · [Français](FR-UO-Commands-08#entry-api-uo-findtypeex) · [Italiano](IT-UO-Commands-08#entry-api-uo-findtypeex) · [Español](ES-UO-Commands-08#entry-api-uo-findtypeex) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findtypeex) · [日本語](JA-UO-Commands-08#entry-api-uo-findtypeex) · [한국어](KO-UO-Commands-08#entry-api-uo-findtypeex)

<a name="entry-api-uo-findtypeex-uofindtypeex"></a>
## UO.FindTypeEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-findtypeex-firme-c"></a>
### Firme C

```csharp
int UO.FindTypeEx(object? objType, object? color, object? container, object? inSub);
```

Cerca un grafico e un colore in un contenitore o per terra e restituisce quello trovato ID.

<a name="entry-api-uo-findtypeex-parametri"></a>
### Parametri

- `objType` - Grafico/body, non elemento serial. 0..65534 - grafica specifica; -1 o 0xFFFF - qualsiasi. Anche altri negativi int in questo client rimuovono il filtro.
- `color` — Tonalità, non il numero di elementi. 0 - oggetto non verniciato; -1 o 0xFFFF - qualsiasi hue. Anche gli altri negativi int rimuovono il filtro colorato.
- `container` - Terra: UO.Ground(), 0, -1, 0xFFFFFFFF o corda ground. Backpack: string backpack or its serial. Sono accettati i valori decimali/esadecimali serial e il nome AddObject. my seleziona l'intero inventario del suo personaggio, compreso l'equipaggiamento e le borse annesse. Un nome sconosciuto causa un errore di script. Controlla il serial risultante: l'esplicito 0 seleziona il terreno. I nomi ground/backpack sono più chiari delle designazioni numeriche, che differiscono tra le famiglie di comandi.
- `inSub` - Obbligatorio true/false (1/0). false - contenuto diretto di uno specifico contenitore; true – caricati anche sacchi annidati. Per la terra la ricorsione non cambia nulla. my seleziona già tutto l'inventario del personaggio.

<a name="entry-api-uo-findtypeex-valore-restituito"></a>
### Valore restituito

int: serial prima corrispondenza nell'ordine di attraversamento locale; 0 se non ci sono corrispondenze. Non graphic, conteggio, array o bool. Controlla il risultato != 0, non il risultato == true o il risultato == 1. Una pila è considerata un oggetto; Mobile: un oggetto e un'unità. L'ordine non implica vicinanza e non è garantito tra le ricerche.

<a name="entry-api-uo-findtypeex-comportamento"></a>
### Comportamento

- Sono necessari tutti e quattro gli argomenti posizionali. Non sono presenti argomenti facoltativi.
- Earth utilizza FindDistance e FindVertical di questo script, esclude self e include l'oggetto e il cellulare appropriati. La ricerca all'interno di un contenitore specifico non applica questi limiti di distanza/altezza. In entrambi i casi sono esclusi Ignore e gli oggetti distrutti.
- Prima del bypass, FindItem, FindCount, FindFullQuantity e GetFoundItems vengono cancellati. Si riferiscono quindi a questa ricerca; la ricerca vuota lascia zeri e un array vuoto. FindFullQuantity riassume il numero massimo di articoli (1, Importo) e per 1 per dispositivi mobili. FindQuantity legge la quantità corrente FindItem. Salva GetFoundItems se, dopo un'altra ricerca, la lista precedente è ancora necessaria.
- Il ponte attraversa gli elementi caricati una volta, quindi Mobile se è selezionata la terra. Il tipo, il colore e almeno un contenitore devono corrispondere. Un oggetto viene conteggiato una volta, anche se soddisfa diverse condizioni. Non esiste una traversata completa e ripetuta del mondo per ciascuna combinazione.
- Vengono letti solo i dati ricevuti dal client. I contenitori non si aprono, le celle della mappa non si caricano, non avviene alcun trasferimento. Un risultato vuoto non prova che il forziere sul server sia vuoto. Se è necessario un collegamento attivo, seleziona Connected: la ricerca stessa legge lo stato locale.
- La prima corrispondenza locale viene archiviata qui; un nome sconosciuto non sposta la ricerca sullo zaino. Ground accetta anche 0; il tuo FindDistance predefinito 18, massimo 255. Queste sono le caratteristiche di questo cliente.

<a name="entry-api-uo-findtypeex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-findtypeex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-findtypeex-1-contenuto-diretto-dello-zaino---sceneggiatura-diretta"></a>
#### 1. Contenuto diretto dello zaino - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0x0EED - oro, -1 - qualsiasi hue; backpack/false esclude i sacchetti annidati. Le tre righe restituiscono il primo ID in esadecimale senza 0x, il numero di oggetti e la somma di quelli. Due pile di 20 e 50: oggetti 2, unità 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-findtypeex-2-funzione-di-ricerca-sul-terreno-a-tempo-pieno---funzione-script"></a>
#### 2. Funzione di ricerca sul terreno a tempo pieno - Funzione script

**Parametri e flusso di esecuzione:**

- raggio=5 e altezza=10 operano all'interno di FindGoldNearSelf. Infine ripristina entrambi i limiti anche in caso di reso o errore. La funzione restituisce serial oro o 0; Controlli principali != 0 prima dell'output.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-findtypeex-3-nome-del-contenitore-e-contenitori-nidificati-classe-di-script"></a>
#### 3. Nome del contenitore e contenitori nidificati: classe di script

**Parametri e flusso di esecuzione:**

- GetSerial consente backpack; il controllo dello zero impedisce la selezione casuale del terreno. AddObject salva ID come search_bag. true include sacchetti annidati. GetFoundItems memorizza un array separato; IsObjectExists ricontrolla ogni ID.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findtypeex-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-findtypeex-uofindtypeexobjtype-color-container-insub--uofindtypeexanyanyanyany"></a>
#### `UO.FindTypeEx(objType, color, container, inSub)` — `UO.FindTypeEx(Any,Any,Any,Any)`

**Parametri:** `objType` (Any), `color` (Any), `container` (Any), `inSub` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-6#helper-69f8cd050831ea82).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](IT-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](IT-Runtime-Helpers-0#helper-09b9a361f969b594): `StealthContainer(2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "findtypeex": return new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findtypesarrayex"></a>

[Українська](UO-Commands-09#entry-api-uo-findtypesarrayex) · [Русский](RU-UO-Commands-09#entry-api-uo-findtypesarrayex) · [English](EN-UO-Commands-07#entry-api-uo-findtypesarrayex) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findtypesarrayex) · [Français](FR-UO-Commands-08#entry-api-uo-findtypesarrayex) · [Italiano](IT-UO-Commands-08#entry-api-uo-findtypesarrayex) · [Español](ES-UO-Commands-08#entry-api-uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findtypesarrayex) · [日本語](JA-UO-Commands-08#entry-api-uo-findtypesarrayex) · [한국어](KO-UO-Commands-08#entry-api-uo-findtypesarrayex)

<a name="entry-api-uo-findtypesarrayex-uofindtypesarrayex"></a>
## UO.FindTypesArrayEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-findtypesarrayex-firme-c"></a>
### Firme C

```csharp
int UO.FindTypesArrayEx(object? objTypes, object? colors, object? containers, object? inSub);
```

In un attraversamento cerca grafici, colori e contenitori diversi e restituisce quello trovato ID. L'elenco completo viene letto tramite GetFoundItems.

<a name="entry-api-uo-findtypesarrayex-parametri"></a>
### Parametri

- `objTypes` - Grafico/body, non elemento serial. 0..65534 - grafica specifica; -1 o 0xFFFF - qualsiasi. Anche altri negativi int in questo client rimuovono il filtro.
- `colors` — Tonalità, non il numero di elementi. 0 - oggetto non verniciato; -1 o 0xFFFF - qualsiasi hue. Anche gli altri negativi int rimuovono il filtro colorato.
- `containers` - Terra: UO.Ground(), 0, -1, 0xFFFFFFFF o corda ground. Backpack: string backpack or its serial. Sono accettati i valori decimali/esadecimali serial e il nome AddObject. my seleziona l'intero inventario del suo personaggio, compreso l'equipaggiamento e le borse annesse. Un nome sconosciuto causa un errore di script. Controlla il serial risultante: l'esplicito 0 seleziona il terreno. I nomi ground/backpack sono più chiari delle designazioni numeriche, che differiscono tra le famiglie di comandi.
- `inSub` - Obbligatorio true/false (1/0). false - contenuto diretto di uno specifico contenitore; true – caricati anche sacchi annidati. Per la terra la ricorsione non cambia nulla. my seleziona già tutto l'inventario del personaggio.

<a name="entry-api-uo-findtypesarrayex-valore-restituito"></a>
### Valore restituito

int: serial prima corrispondenza nell'ordine di attraversamento locale; 0 se non ci sono corrispondenze. Non graphic, conteggio, array o bool. Controlla il risultato != 0, non il risultato == true o il risultato == 1. Una pila è considerata un oggetto; Mobile: un oggetto e un'unità. L'ordine non implica vicinanza e non è garantito tra le ricerche.

<a name="entry-api-uo-findtypesarrayex-comportamento"></a>
### Comportamento

- Viene passato l'array; un singolo valore viene anche trattato come un array di un elemento. dichiarando i valori della variabile[1] si creano gli indici 0 e 1: riempili ciascuno. Tipi e colori sono opzioni indipendenti, non coppie per indice. Una maschera "qualsiasi" in qualsiasi posizione o un array vuoto di tipi/colori rimuove questo filtro. Una serie vuota di contenitori seleziona l'inventario del personaggio. Le ripetizioni e le intersezioni dei contenitori non duplicano ID.
- Sono necessari tutti e quattro gli argomenti posizionali. Non sono presenti argomenti facoltativi.
- Earth utilizza FindDistance e FindVertical di questo script, esclude self e include l'oggetto e il cellulare appropriati. La ricerca all'interno di un contenitore specifico non applica questi limiti di distanza/altezza. In entrambi i casi sono esclusi Ignore e gli oggetti distrutti.
- Prima del bypass, FindItem, FindCount, FindFullQuantity e GetFoundItems vengono cancellati. Si riferiscono quindi a questa ricerca; la ricerca vuota lascia zeri e un array vuoto. FindFullQuantity riassume il numero massimo di articoli (1, Importo) e per 1 per dispositivi mobili. FindQuantity legge la quantità corrente FindItem. Salva GetFoundItems se, dopo un'altra ricerca, la lista precedente è ancora necessaria.
- Il ponte attraversa gli elementi caricati una volta, quindi Mobile se è selezionata la terra. Il tipo, il colore e almeno un contenitore devono corrispondere. Un oggetto viene conteggiato una volta, anche se soddisfa diverse condizioni. Non esiste una traversata completa e ripetuta del mondo per ciascuna combinazione.
- Vengono letti solo i dati ricevuti dal client. I contenitori non si aprono, le celle della mappa non si caricano, non avviene alcun trasferimento. Un risultato vuoto non prova che il forziere sul server sia vuoto. Se è necessario un collegamento attivo, seleziona Connected: la ricerca stessa legge lo stato locale.
- La prima corrispondenza locale viene archiviata qui; un nome sconosciuto non sposta la ricerca sullo zaino. Ground accetta anche 0; il tuo FindDistance predefinito 18, massimo 255. Queste sono le caratteristiche di questo cliente.

<a name="entry-api-uo-findtypesarrayex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-findtypesarrayex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-findtypesarrayex-1-due-grafici-a-terra-sceneggiatura-diretta"></a>
#### 1. Due grafici a terra: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- i tipi contengono oro 0x0EED e perla nera 0x0F7A; un colore=-1 - qualsiasi hue, uno Ground - terra. false non cambia nulla sulla terra. Si applicano i limiti di ricerca attuali. ID, vengono emessi il numero di oggetti e la somma delle unità.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-findtypesarrayex-2-oro-nello-zaino-e-a-terra---funzione-script"></a>
#### 2. Oro nello zaino e a terra - funzione script

**Parametri e flusso di esecuzione:**

- tipi: solo oro; colori: qualsiasi hue. Container - backpack e terra; true include sacchetti annidati. Vengono emessi oggetti/pile e unità da entrambe le aree, ciascun oggetto viene conteggiato una volta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

<a name="entry-api-uo-findtypesarrayex-3-funzione-completa-con-elenco-dei-risultati---classe-di-script"></a>
#### 3. Funzione completa con elenco dei risultati - Classe di script

**Parametri e flusso di esecuzione:**

- SearchTypesIn(contenitore,firstType,secondType) restituisce un Array<int>, mentre il comando integrato restituisce un singolo int ID. La funzione completa sopra riempie gli array, cerca ricorsivamente e copia immediatamente GetFoundItems. Main controlla ogni ID memorizzato e lo emette.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findtypesarrayex-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-findtypesarrayex-uofindtypesarrayexobjtypes-colors-containers-insub--uofindtypesarrayexanyanyanyany"></a>
#### `UO.FindTypesArrayEx(objTypes, colors, containers, inSub)` — `UO.FindTypesArrayEx(Any,Any,Any,Any)`

**Parametri:** `objTypes` (Any), `colors` (Any), `containers` (Any), `inSub` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-5cc810478c26d940).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`](IT-Runtime-Helpers-3#helper-3e7af55ca025133f): `bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1), searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](IT-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "findtypesarrayex":

                    InjectionValue[] searchContainers = arguments[2].Kind == InjectionValueKind.Array

                        ? arguments[2].Array : new[] { arguments[2] };

                    return new InjectionValue(bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array

                        ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1),

                        searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findvertical"></a>

[Українська](UO-Commands-09#entry-api-uo-findvertical) · [Русский](RU-UO-Commands-09#entry-api-uo-findvertical) · [English](EN-UO-Commands-07#entry-api-uo-findvertical) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findvertical) · [Français](FR-UO-Commands-08#entry-api-uo-findvertical) · [Italiano](IT-UO-Commands-08#entry-api-uo-findvertical) · [Español](ES-UO-Commands-08#entry-api-uo-findvertical) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findvertical) · [日本語](JA-UO-Commands-08#entry-api-uo-findvertical) · [한국어](KO-UO-Commands-08#entry-api-uo-findvertical)

<a name="entry-api-uo-findvertical-uofindvertical"></a>
## UO.FindVertical

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-findvertical-firme-c"></a>
### Firme C

```csharp
int UO.FindVertical();
void UO.FindVertical(object? value);
```

Legge o modifica il dislivello consentito nella ricerca predefinita.

<a name="entry-api-uo-findvertical-parametri"></a>
### Parametri

- `value` — Opzionale int. Senza discussione: lettura; valore: impostazione. Il valore è limitato all'intervallo 0..120; il negativo diventa 0 anziché illimitato. Nel nuovo runtime: 2; lo stato ripristinato potrebbe contenere un valore diverso. Il numero frazionario viene troncato a zero; sono accettabili anche stringhe numeriche double/0x. Utilizzare int per evitare la conversione implicita.

<a name="entry-api-uo-findvertical-valore-restituito"></a>
### Valore restituito

Senza argomenti: int - limite corrente (differenza nelle unità mondiali Z), non trovato ID, numero di oggetti o bool. 0 significa limite zero, non fallimento. Con valore: void - nessun valore; questa non è true/false o la vecchia impostazione. Una volta installato, leggi FindVertical() per scoprire il valore memorizzato.

<a name="entry-api-uo-findvertical-comportamento"></a>
### Comportamento

- Altezza: addominali(object.Z - player.Z), in entrambe le direzioni, compreso il bordo. Per 0 è adatto solo lo stesso Z. Questo non è il numero del piano o il numero di celle orizzontali.
- L'impostazione viene memorizzata nel runtime dello script corrente; le sue procedure utilizzano un singolo valore. I runtime indipendenti hanno impostazioni separate. La lettura e la scrittura non attivano una ricerca, cancellano FindItem/FindCount/GetFoundItems, inviano un pacchetto, spostano un personaggio o caricano oggetti distanti.
- FindTypeEx e FindTypesArrayEx utilizzano questi limiti durante la ricerca a terra, ma non all'interno del contenitore. I restanti filtri sono type, hue, Ignore e la presenza di un oggetto caricato. FindAtCoord ignores both limits. Nei comandi estesi, la distanza esplicita/maxZ può sovrascrivere le impostazioni; -1 in tali parametri significa prendere l'impostazione, invece di impostare l'impostazione stessa su -1. FindList filtra anche Z durante la ricerca dei contenitori; l'eccezione del contenitore specificato non si applica ad esso.
- Prima di effettuare una ricerca temporanea, salvare il valore e ripristinarlo in Finalmente. L'installazione non viene annullata automaticamente. Finalmente funziona con il completamento normale e con un errore di script rilevato; L'arresto di emergenza non può essere utilizzato come meccanismo di pulizia.

<a name="entry-api-uo-findvertical-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-findvertical-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="entry-api-uo-findvertical-1-lettura-impostazione-e-limite-di-intervallo---script-diretto"></a>
#### 1. Lettura, impostazione e limite di intervallo - Script diretto

**Parametri e flusso di esecuzione:**

- precedente salva l'impostazione attuale. valore:=10 imposta il limite normale; 1000 mostra il limite a 120. Print legge il risultato come una chiamata separata senza argomenti. Finalmente ripristina il precedente.

```csharp
var previous = UO.FindVertical();
try
{
    UO.FindVertical(10);
    UO.Print(Convert.ToString(UO.FindVertical()));
    UO.FindVertical(1000);
    UO.Print(Convert.ToString(UO.FindVertical()));
}
finally
{
    UO.FindVertical(previous);
}
```

<a name="entry-api-uo-findvertical-2-ricerca-temporanea-sul-terreno---funzione-script"></a>
#### 2. Ricerca temporanea sul terreno - Funzione script

**Parametri e flusso di esecuzione:**

- precedente salva l'impostazione del codice chiamante. 10 cambia solo FindVertical; il secondo limite rimane lo stesso. 0x0EED - grafica dorata, -1 - qualsiasi hue, Contenitore=-1 - mondo, false - senza ricorsione del contenitore. id - uno serial; != 0 verifica la disponibilità. FindCount conta interi oggetti/pile. Infine ripristina l'impostazione, non l'elenco dei risultati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.FindVertical();
    try
    {
        UO.FindVertical(10);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindVertical(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-findvertical-3-funzione-completa-countgroundinrange---classe-di-script"></a>
#### 3. Funzione completa CountGroundInRange - classe di script

**Parametri e flusso di esecuzione:**

- CountGroundInRange(graphic, raggio, altezza) memorizza entrambi i limiti, imposta raggio=5 e altezza=10, cerca graphic=0x0EED e restituisce FindCount(). Una pila è considerata un oggetto. La funzione completa viene fornita dopo Main. Ripristina infine entrambi i limiti anche in uscita tramite ritorno; il risultato della ricerca rimane disponibile.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findvertical-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-findvertical-uofindvertical--uofindvertical"></a>
#### `UO.FindVertical()` — `UO.FindVertical()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-C#helper-c8671ba0e30df4a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](IT-Runtime-Helpers-8#helper-8a6e36f69d4d46ac): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](IT-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<a name="entry-api-uo-findvertical-uofindverticalvalue--uofindverticalany"></a>
#### `UO.FindVertical(value)` — `UO.FindVertical(Any)`

**Parametri:** `value` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-C#helper-c8671ba0e30df4a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](IT-Runtime-Helpers-8#helper-8a6e36f69d4d46ac): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](IT-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fireresist"></a>

[Українська](UO-Commands-09#entry-api-uo-fireresist) · [Русский](RU-UO-Commands-09#entry-api-uo-fireresist) · [English](EN-UO-Commands-07#entry-api-uo-fireresist) · [Deutsch](DE-UO-Commands-08#entry-api-uo-fireresist) · [Français](FR-UO-Commands-08#entry-api-uo-fireresist) · [Italiano](IT-UO-Commands-08#entry-api-uo-fireresist) · [Español](ES-UO-Commands-08#entry-api-uo-fireresist) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-fireresist) · [日本語](JA-UO-Commands-08#entry-api-uo-fireresist) · [한국어](KO-UO-Commands-08#entry-api-uo-fireresist)

<a name="entry-api-uo-fireresist-uofireresist"></a>
## UO.FireResist

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-fireresist-firme-c"></a>
### Firme C

```csharp
int UO.FireResist();
```

Legge il campo di resistenza del personaggio attuale: fuoco.

<a name="entry-api-uo-fireresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-fireresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="entry-api-uo-fireresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FireResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-fireresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-fireresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.FireResist();
UO.Print("FireResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-fireresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.FireResist();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-fireresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.FireResist();
    await Delay(500);
    var after = UO.FireResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-fireresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.FireResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fireresist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-fireresist-uofireresist--uofireresist"></a>
#### `UO.FireResist()` — `UO.FireResist()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-f10bb012b7c803ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](IT-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "fireresist": return new InjectionValue(bridge.FireResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-flying"></a>

[Українська](UO-Commands-09#entry-api-uo-flying) · [Русский](RU-UO-Commands-09#entry-api-uo-flying) · [English](EN-UO-Commands-07#entry-api-uo-flying) · [Deutsch](DE-UO-Commands-08#entry-api-uo-flying) · [Français](FR-UO-Commands-08#entry-api-uo-flying) · [Italiano](IT-UO-Commands-08#entry-api-uo-flying) · [Español](ES-UO-Commands-08#entry-api-uo-flying) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-flying) · [日本語](JA-UO-Commands-08#entry-api-uo-flying) · [한국어](KO-UO-Commands-08#entry-api-uo-flying)

<a name="entry-api-uo-flying-uoflying"></a>
## UO.Flying

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-flying-firme-c"></a>
### Firme C

```csharp
int UO.Flying();
int UO.Flying(object? id);
```

Controlla se il personaggio sta attualmente volando. Questo di solito è necessario per Gargoyle: ad esempio prima di iniziare una rotta o prima di richiedere l'abilitazione di un volo. Risponde alla domanda "il mio personaggio sta volando adesso?" senza discussione. Il comando legge solo lo stato: non abilita il volo, l'atterraggio o il movimento del personaggio.

<a name="entry-api-uo-flying-parametri"></a>
### Parametri

- `id` - Carattere serial opzionale: numero, stringa esadecimale, self, lasttarget o nome memorizzato tramite UO.AddObject. Senza discussione, il tuo personaggio viene utilizzato. Questo è ID dello specifico mobile, non graphic/type e non la coordinata di Z. Un nome sconosciuto, mancante/rimosso mobile o un elemento dà 0.

<a name="entry-api-uo-flying-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - mobile ha IsFlying, 0 non ha flag o mobile manca. L'altitudine Z di per sé non significa volo.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-flying-comportamento"></a>
### Comportamento

- La principale applicazione di gioco è il volo di Gargoyle. Il getter però non controlla la corsa: in questo client legge il bit 0x04 del mobile con versione del protocollo 7.0.0.0 e successive. Sul vecchio protocollo restituisce 0. Stare su un tetto, la Z alta, le animazioni delle ali o la stessa corsa dei Gargoyle non sono prova che il volo sia abilitato.
- C'è un UO.ToggleFly() separato per cambiare stato: invia una richiesta di commutazione anziché un comando di "accensione". Se stai già volando, una chiamata ripetuta richiede l'atterraggio. Il server potrebbe non funzionare; dopo la richiesta, leggere nuovamente Flying con un'attesa limitata. false è possibile anche senza personaggi/dati disponibili, quindi controlla Connected prima di giocare.
- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="entry-api-uo-flying-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-flying-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Flying();
UO.Print("Flying: " + Convert.ToString(result));
```

<a name="entry-api-uo-flying-1-controlla-la-modalità-prima-della-successiva-istruzione-di-script-script-diretto"></a>
#### 1. Controlla la modalità prima della successiva istruzione di script: script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote indicano self. true è uguale a 1, false è uguale a 0; se UO.Flying() { ... } è accettabile. Questo esempio non cambia nulla.

```csharp
var active = UO.Flying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-flying-2-controlla-il-carattere-precedentemente-selezionato---la-funzione-dello-script"></a>
#### 2. Controlla il carattere precedentemente selezionato - la funzione dello script

**Parametri e flusso di esecuzione:**

- ReadState(obj) prende serial/alias e restituisce lo stato. La definizione completa è riportata di seguito; l'assenza di un oggetto viene gestita prima della lettura. Anche il carattere di qualcun altro viene controllato rispetto ai dati già ricevuti dal client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.Flying(obj);
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-flying-3-richiedi-un-volo-una-volta-e-attendi-il-risultato-lezione-di-scenario"></a>
#### 3. Richiedi un volo una volta e attendi il risultato: lezione di scenario

**Parametri e flusso di esecuzione:**

- L'esempio è per il tuo Gargoyle su un server che supporta il volo. EnsureFlight(timeoutMs) restituisce 1/true se si osserva il volo, altrimenti 0/false. 2000 — limite di attesa in millisecondi; controlla ogni 50 ms. Se stai già volando, ToggleFly non viene chiamato. Viene inviata al massimo una richiesta, poi viene controllato lo stato della risposta. La pausa dello script/il ritardo della pianificazione può aumentare il tempo reale.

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.Flying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.Flying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.Flying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-flying-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-flying-uoflying--uoflying"></a>
#### `UO.Flying()` — `UO.Flying()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Flying`](IT-Runtime-Helpers-B#helper-ba1d4031a6773bc6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](IT-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Flying() => bridge.Flying(bridge.Self);
```

<a name="entry-api-uo-flying-uoflyingid--uoflyingany"></a>
#### `UO.Flying(id)` — `UO.Flying(Any)`

**Parametri:** `id` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Flying`](IT-Runtime-Helpers-E#helper-e6eaa8d95ceee015).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](IT-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Flying(InjectionValue id) => bridge.Flying(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-followers"></a>

[Українська](UO-Commands-09#entry-api-uo-followers) · [Русский](RU-UO-Commands-10#entry-api-uo-followers) · [English](EN-UO-Commands-07#entry-api-uo-followers) · [Deutsch](DE-UO-Commands-08#entry-api-uo-followers) · [Français](FR-UO-Commands-08#entry-api-uo-followers) · [Italiano](IT-UO-Commands-08#entry-api-uo-followers) · [Español](ES-UO-Commands-08#entry-api-uo-followers) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-followers) · [日本語](JA-UO-Commands-09#entry-api-uo-followers) · [한국어](KO-UO-Commands-08#entry-api-uo-followers)

<a name="entry-api-uo-followers-uofollowers"></a>
## UO.Followers

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-followers-firme-c"></a>
### Firme C

```csharp
int UO.Followers();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot di controllo degli animali domestici occupati.

<a name="entry-api-uo-followers-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-followers-valore-restituito"></a>
### Valore restituito

int - slot di controllo animali occupati, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="entry-api-uo-followers-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.Followers se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsCurrent/Followers segnala gli slot di controllo occupati dal suo stato type >= 3. Un animale domestico può occupare più slot; Le regole per le creature evocate e addomesticate sono stabilite dal server. Questo non è il numero di mobile visibili, non l'elenco degli animali domestici ID e non il numero di animali nelle vicinanze.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="entry-api-uo-followers-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-followers-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Followers();
UO.Print("Followers: " + Convert.ToString(result));
```

<a name="entry-api-uo-followers-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
#### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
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

<a name="entry-api-uo-followers-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
#### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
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

<a name="entry-api-uo-followers-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
#### 3. Controllo di riutilizzo per creature con costi diversi - classe dello scenario

**Parametri e flusso di esecuzione:**

- CanAddFollower è un helper utente completamente dichiarato, non un nuovo comando UO. Restituisce 1/true se c'è un limite di cache sufficiente, altrimenti 0/false. Il parametro extraSlots è il costo della creatura che viene AGGIUNTA, non il suo type/ID. 2 - esempio; La funzione non doma né evoca. Il controllo deve essere ripetuto immediatamente prima dell'azione.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

        var current = UO.Followers();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-followers-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-followers-uofollowers--uofollowers"></a>
#### `UO.Followers()` — `UO.Followers()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Followers]`](IT-Runtime-Helpers-F#helper-f2cd726d2294c454).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](IT-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-followersmax"></a>

[Українська](UO-Commands-10#entry-api-uo-followersmax) · [Русский](RU-UO-Commands-10#entry-api-uo-followersmax) · [English](EN-UO-Commands-07#entry-api-uo-followersmax) · [Deutsch](DE-UO-Commands-08#entry-api-uo-followersmax) · [Français](FR-UO-Commands-08#entry-api-uo-followersmax) · [Italiano](IT-UO-Commands-08#entry-api-uo-followersmax) · [Español](ES-UO-Commands-08#entry-api-uo-followersmax) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-followersmax) · [日本語](JA-UO-Commands-09#entry-api-uo-followersmax) · [한국어](KO-UO-Commands-08#entry-api-uo-followersmax)

<a name="entry-api-uo-followersmax-uofollowersmax"></a>
## UO.FollowersMax

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-followersmax-firme-c"></a>
### Firme C

```csharp
int UO.FollowersMax();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot massimi di controllo degli animali domestici.

<a name="entry-api-uo-followersmax-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-followersmax-valore-restituito"></a>
### Valore restituito

int - slot massimi per il controllo degli animali domestici, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="entry-api-uo-followersmax-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FollowersMax se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsMax/FollowersMax riporta il limite totale di slot consentito dal server dallo stato type >= 3, non gli slot liberi. Potrebbero esserci più slot occupati rispetto al limite. Considera la capacità libera come corrente massima, sostituendo il risultato negativo con 0. La squadra non rilascia nulla, non doma né invoca nulla.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="entry-api-uo-followersmax-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-followersmax-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.FollowersMax();
UO.Print("FollowersMax: " + Convert.ToString(result));
```

<a name="entry-api-uo-followersmax-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
#### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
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

<a name="entry-api-uo-followersmax-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
#### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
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

<a name="entry-api-uo-followersmax-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
#### 3. Controllo di riutilizzo per creature con costi diversi - classe dello scenario

**Parametri e flusso di esecuzione:**

- CanAddFollower è un helper utente completamente dichiarato, non un nuovo comando UO. Restituisce 1/true se c'è un limite di cache sufficiente, altrimenti 0/false. Il parametro extraSlots è il costo della creatura che viene AGGIUNTA, non il suo type/ID. 2 - esempio; La funzione non doma né evoca. Il controllo deve essere ripetuto immediatamente prima dell'azione.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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
        var maximum = UO.FollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-followersmax-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-followersmax-uofollowersmax--uofollowersmax"></a>
#### `UO.FollowersMax()` — `UO.FollowersMax()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [FollowersMax]`](IT-Runtime-Helpers-0#helper-0105e30390d979e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](IT-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fontcolor"></a>

[Українська](UO-Commands-10#entry-api-uo-fontcolor) · [Русский](RU-UO-Commands-10#entry-api-uo-fontcolor) · [English](EN-UO-Commands-07#entry-api-uo-fontcolor) · [Deutsch](DE-UO-Commands-08#entry-api-uo-fontcolor) · [Français](FR-UO-Commands-08#entry-api-uo-fontcolor) · [Italiano](IT-UO-Commands-08#entry-api-uo-fontcolor) · [Español](ES-UO-Commands-08#entry-api-uo-fontcolor) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-fontcolor) · [日本語](JA-UO-Commands-09#entry-api-uo-fontcolor) · [한국어](KO-UO-Commands-08#entry-api-uo-fontcolor)

<a name="entry-api-uo-fontcolor-uofontcolor"></a>
## UO.FontColor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-fontcolor-firme-c"></a>
### Firme C

```csharp
void UO.FontColor(object? color);
```

Imposta hue sul successivo UO.UOAMessage locale di questo script. Non cambia il colore del discorso del personaggio, il normale tema UO.Print, InfoFindList o IDE.

<a name="entry-api-uo-fontcolor-parametri"></a>
### Parametri

- `color` — Indice numerico obbligatorio hue 0..65535, ad esempio 0x0044. Questo non è RGB. int è memorizzato all'interno e quando l'output viene ridotto a ushort; -1 NON significa reset e diventa 65535. Il valore iniziale del nuovo runtime è 0x03B2. Non esiste forma senza argomento.

<a name="entry-api-uo-fontcolor-valore-restituito"></a>
### Valore restituito

void: nessun risultato, vecchio colore o segno di successo. Per ripristinare l'impostazione in un secondo momento, memorizza il hue selezionato in una variabile di script.

<a name="entry-api-uo-fontcolor-comportamento"></a>
### Comportamento

- Cambia solo stato.FontColor, non stampa un messaggio né invia un pacchetto di rete.
- Valido fino al successivo FontColor nello stesso runtime. Un'altra scrittura indipendente ha il proprio stato. UO.Print(text,color) imposta direttamente il colore e non legge FontColor.

<a name="entry-api-uo-fontcolor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-fontcolor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FontColor");
UO.FontColor(0x0021);
```

<a name="entry-api-uo-fontcolor-1-evidenzia-avviso-inventario---script-diretto"></a>
#### 1. Evidenzia Avviso inventario - Script diretto

**Parametri e flusso di esecuzione:**

- 0x0021 — indice hue; La tonalità finale dipende dai file tonalità del cliente. Il messaggio è visibile localmente; non è parlato dal personaggio.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-fontcolor-2-procedura-generale-di-notifica-del-colore---funzione-script"></a>
#### 2. Procedura generale di notifica del colore - Funzione script

**Parametri e flusso di esecuzione:**

- L'avviso completo accetta testo e hue. L'ultimo hue installato rimane per il successivo UOAMessage di questo runtime. Non esiste FontColor() integrato per la lettura qui.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="entry-api-uo-fontcolor-3-ripristina-colore-base-noto---classe-script"></a>
#### 3. Ripristina colore base noto - Classe script

**Parametri e flusso di esecuzione:**

- 0x03B2 — valore iniziale FontColor del nuovo runtime. Infine restituisce esattamente la base selezionata in caso di normale completamento/gestione degli errori; non ripristina il valore precedente sconosciuto.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fontcolor-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-fontcolor-uofontcolorcolor--uofontcolorany"></a>
#### `UO.FontColor(color)` — `UO.FontColor(Any)`

**Parametri:** `color` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-8#helper-89671fd2258300b2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-forget"></a>

[Українська](UO-Commands-10#entry-api-uo-forget) · [Русский](RU-UO-Commands-10#entry-api-uo-forget) · [English](EN-UO-Commands-07#entry-api-uo-forget) · [Deutsch](DE-UO-Commands-08#entry-api-uo-forget) · [Français](FR-UO-Commands-08#entry-api-uo-forget) · [Italiano](IT-UO-Commands-08#entry-api-uo-forget) · [Español](ES-UO-Commands-08#entry-api-uo-forget) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-forget) · [日本語](JA-UO-Commands-09#entry-api-uo-forget) · [한국어](KO-UO-Commands-08#entry-api-uo-forget)

<a name="entry-api-uo-forget-uoforget"></a>
## UO.Forget

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-forget-firme-c"></a>
### Firme C

```csharp
void UO.Forget(object? name);
```

Senza messaggio, rimuove il nome memorizzato dagli oggetti runtime.

<a name="entry-api-uo-forget-parametri"></a>
### Parametri

- `name` — Il nome della voce che viene convertito in string.

<a name="entry-api-uo-forget-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="entry-api-uo-forget-comportamento"></a>
### Comportamento

- Il ramo chiama state.Objects.Remove. A differenza di DeleteObject, questo modulo non stampa una conferma né segnala un nome mancante. L'oggetto del mondo di gioco non viene eliminato.

<a name="entry-api-uo-forget-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-forget-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Forget");
UO.Forget("temporary");
```

<a name="entry-api-uo-forget-1-elimina-nome-temporaneo---script-diretto"></a>
#### 1. Elimina nome temporaneo - script diretto

**Parametri e flusso di esecuzione:**

- Viene rimossa solo l'associazione del nome con serial.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

<a name="entry-api-uo-forget-2-nome-mancante-funzione-dello-script"></a>
#### 2. Nome mancante: funzione dello script

**Parametri e flusso di esecuzione:**

- È consentito un nome mancante senza messaggio.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Forget("missing-example-name");
    return null;
}
```

<a name="entry-api-uo-forget-3-nome-dalla-variabile---classe-di-script"></a>
#### 3. Nome dalla variabile - classe di script

**Parametri e flusso di esecuzione:**

- La cancellazione si riferisce alla stringa esatta del nome.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-forget-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-forget-uoforgetname--uoforgetany"></a>
#### `UO.Forget(name)` — `UO.Forget(Any)`

**Parametri:** `name` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-D#helper-d3a33f11dfa9fd9d).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](IT-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-foundedparamid"></a>

[Українська](UO-Commands-10#entry-api-uo-foundedparamid) · [Русский](RU-UO-Commands-10#entry-api-uo-foundedparamid) · [English](EN-UO-Commands-08#entry-api-uo-foundedparamid) · [Deutsch](DE-UO-Commands-08#entry-api-uo-foundedparamid) · [Français](FR-UO-Commands-08#entry-api-uo-foundedparamid) · [Italiano](IT-UO-Commands-08#entry-api-uo-foundedparamid) · [Español](ES-UO-Commands-08#entry-api-uo-foundedparamid) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-foundedparamid) · [日本語](JA-UO-Commands-09#entry-api-uo-foundedparamid) · [한국어](KO-UO-Commands-08#entry-api-uo-foundedparamid)

<a name="entry-api-uo-foundedparamid-uofoundedparamid"></a>
## UO.FoundedParamId

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-foundedparamid-firme-c"></a>
### Firme C

```csharp
dynamic UO.FoundedParamId();
```

Restituisce il numero dell'alternativa del modello di ricerca corrispondente.

<a name="entry-api-uo-foundedparamid-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-foundedparamid-valore-restituito"></a>
### Valore restituito

int è l'indice da 0 nell'elenco delle alternative non vuote fino a |: successo|fallito dà 0 per successo e 1 per fallito. Se sono presenti più alternative adatte, viene presa la prima nel modello. Senza partita o dopo un diretto Journal anche 0. Questo non è il serial dell'autore, né il numero di riga, né il type del messaggio.

<a name="entry-api-uo-foundedparamid-comportamento"></a>
### Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Per prima cosa controlla il risultato della ricerca > 0. Il valore di 0 di per sé non conferma il successo. Gli spazi marginali e le alternative vuote vengono rimossi prima della numerazione.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . In questo adattamento, ID sta per alternativa, i campi autore e tipo sono disponibili separatamente tramite LineID/LineMsgType.

<a name="entry-api-uo-foundedparamid-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-foundedparamid-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.FoundedParamId();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-foundedparamid-1-due-risultati-sceneggiatura-diretta"></a>
#### 1. Due risultati: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- il successo è un'alternativa a 0, il fallimento è un'alternativa a 1. Il successo della ricerca viene controllato separatamente.
- Questa è l'analisi del testo, non la conferma di un'operazione di gioco da parte del server.

```csharp
if (Truth(UO.InJournal("success|failed") > 0))
{
    var outcome = UO.FoundedParamId();
    if (Truth(outcome == 0))
    {
        UO.Print("Success text");
    }
    else
    {
        UO.Print("Failure text");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-foundedparamid-2-tre-selezioni-senza-maiuscole-e-minuscole---funzione-script"></a>
#### 2. Tre selezioni senza maiuscole e minuscole - funzione script

**Parametri e flusso di esecuzione:**

- -1 disabilita il registro. I risultati 0, 1, 2 corrispondono all'ordine delle alternative.
- Se la stringa contiene più opzioni, viene restituito il primo modello corrispondente in ordine.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InJournal("mining|ore|empty", -1) > 0))
    {
        var kind = UO.FoundedParamId();
        UO.Print("Alternative: " + Convert.ToString(kind));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-foundedparamid-3-salva-risultato-prima-di-leggere-unaltra-riga---classe-di-script"></a>
#### 3. Salva risultato prima di leggere un'altra riga - Classe di script

**Parametri e flusso di esecuzione:**

- Journal(0) modifica la scelta e reimposta le alternative ID, quindi il risultato viene memorizzato in anticipo.
- La nuova chiamata getter dopo Journal non descrive più il modello precedente.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success|failed") > 0))
        {
            var outcome = UO.FoundedParamId();
            var latest = UO.Journal(0);
            UO.Print("Saved outcome: " + Convert.ToString(outcome));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-foundedparamid-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-foundedparamid-uofoundedparamid--uofoundedparamid"></a>
#### `UO.FoundedParamId()` — `UO.FoundedParamId()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-e2e42de373948061).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "foundedparamid":

                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-frozen"></a>

[Українська](UO-Commands-10#entry-api-uo-frozen) · [Русский](RU-UO-Commands-10#entry-api-uo-frozen) · [English](EN-UO-Commands-08#entry-api-uo-frozen) · [Deutsch](DE-UO-Commands-08#entry-api-uo-frozen) · [Français](FR-UO-Commands-08#entry-api-uo-frozen) · [Italiano](IT-UO-Commands-08#entry-api-uo-frozen) · [Español](ES-UO-Commands-08#entry-api-uo-frozen) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-frozen) · [日本語](JA-UO-Commands-09#entry-api-uo-frozen) · [한국어](KO-UO-Commands-08#entry-api-uo-frozen)

<a name="entry-api-uo-frozen-uofrozen"></a>
## UO.Frozen

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-frozen-firme-c"></a>
### Firme C

```csharp
int UO.Frozen();
int UO.Frozen(object? value);
```

Controlla il flag di paralisi del personaggio noto al client.

<a name="entry-api-uo-frozen-parametri"></a>
### Parametri

- `value` - Opzionale serial/ID mobile: numero, stringa esadecimale, self, lasttarget o altro nome di oggetto standard o nome AddObject. Questo non è graphic/type. Senza argomento, viene utilizzato self. Il nome sconosciuto viene risolto in 0; l'obiettivo non si apre.

<a name="entry-api-uo-frozen-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - caricato mobile ha flag IsParalyzed; 0 (condizione non soddisfatta) - nessun flag, mobile sconosciuto, eliminato o l'oggetto è un elemento. Questo non è un momento di paralisi e non garantisce la capacità di muoversi con un risultato di 0.

<a name="entry-api-uo-frozen-comportamento"></a>
### Comportamento

- Usa Paralyzed per controllare la bandiera della paralisi. Le opzioni Is/Get, GetParalisa, Frozen e GetLocked leggono lo stesso flag.
- Il comando legge solo i dati locali. Non applica né rimuove la paralisi, non ne attende la fine e non invia una richiesta di aggiornamento al server.
- Il risultato di questo comando è di tipo int: usa if (valore != 0) o if (valore == 0). Non sono consentiti confronti diretti con true/false e if (valore) in C#. Il valore conserva il significato del flag, non la quantità o ID.

<a name="entry-api-uo-frozen-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-frozen-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Frozen();
UO.Print("Frozen: " + Convert.ToString(result));
```

<a name="entry-api-uo-frozen-1-mettiti-alla-prova-tramite-true---script-diretto"></a>
#### 1. Mettiti alla prova tramite true - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote selezionano self. lo stato memorizza un'istantanea della bandiera; true è la costante numerica 1.
- Un risultato di false non esclude un muro, mancanza di resistenza o altro motivo per fermarsi.

```csharp
var state = UO.Frozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-frozen-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- target memorizza la stringa esadecimale serial dell'ultimo target. IsNpc controlla che sia il mobile caricato, giocatori compresi.
- Il comando con l'argomento legge target. Non sceglie un nuovo personaggio né cambia lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Frozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-frozen-3-attesa-limitata-per-la-rimozione-della-paralisi---classe-scenario"></a>
#### 3. Attesa limitata per la rimozione della paralisi - classe scenario

**Parametri e flusso di esecuzione:**

- Non più di 10 pause per 100 ms. Ogni chiamata senza argomento rilegge self.
- Dopo il ciclo, la presenza di self viene controllata separatamente. Questa è un'osservazione per circa un secondo più l'esecuzione dei comandi e non una rimozione garantita della paralisi.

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
        var attempts = 0;
        while (Truth(Truth(UO.Frozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Frozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-frozen-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-frozen-uofrozen--uofrozen"></a>
#### `UO.Frozen()` — `UO.Frozen()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`](IT-Runtime-Helpers-4#helper-431cdec450491481).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](IT-Runtime-Helpers-0#helper-045fc96bd5074114).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](IT-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](IT-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-frozen-uofrozenvalue--uofrozenany"></a>
#### `UO.Frozen(value)` — `UO.Frozen(Any)`

**Parametri:** `value` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`](IT-Runtime-Helpers-4#helper-431cdec450491481).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](IT-Runtime-Helpers-A#helper-a062bbe7c25d344e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](IT-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](IT-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-funrunning"></a>

[Українська](UO-Commands-10#entry-api-uo-funrunning) · [Русский](RU-UO-Commands-10#entry-api-uo-funrunning) · [English](EN-UO-Commands-08#entry-api-uo-funrunning) · [Deutsch](DE-UO-Commands-08#entry-api-uo-funrunning) · [Français](FR-UO-Commands-09#entry-api-uo-funrunning) · [Italiano](IT-UO-Commands-08#entry-api-uo-funrunning) · [Español](ES-UO-Commands-08#entry-api-uo-funrunning) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-funrunning) · [日本語](JA-UO-Commands-09#entry-api-uo-funrunning) · [한국어](KO-UO-Commands-09#entry-api-uo-funrunning)

<a name="entry-api-uo-funrunning-uofunrunning"></a>
## UO.FunRunning

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-funrunning-firme-c"></a>
### Firme C

```csharp
int UO.FunRunning(object? subrutineName);
```

Controlla se viene eseguita la richiamata C# registrata con il nome specificato. Risultato 1 abilita la pausa manuale; un'attività completata o annullata dà 0.

<a name="entry-api-uo-funrunning-parametri"></a>
### Parametri

- `subrutineName` è il nome della stringa dato da RegisterRoutine. Lo spazio bianco attorno ai bordi viene rimosso; Le ricerche di nomi registrati non fanno distinzione tra maiuscole e minuscole.

<a name="entry-api-uo-funrunning-valore-restituito"></a>
### Valore restituito

int: 1 - la condizione è soddisfatta, 0 - non soddisfatta. Salva il risultato di una chiamata se sono necessari più controlli.

<a name="entry-api-uo-funrunning-comportamento"></a>
### Comportamento

`UO.FunRunning(name) == 0` può verificarsi anche subito dopo una richiesta di annullamento. Non significa che il callback precedente abbia terminato il blocco `finally`. Un altro `CallSub` o `Exec` con lo stesso nome locale viene ignorato finché il worker precedente non termina davvero.

- La registrazione e le attività appartengono alla stessa esecuzione. Un altro personaggio, profilo o esecuzione successiva ha il proprio registro.
- RegisterRoutine accetta `Action`, `Func<Task>` o un delegato con un array di argomenti stringa su Exec. La rimozione della registrazione non esegue il codice e impedisce ulteriori ricerche del nome.
- Lo script principale deve rimanere attivo finché sono necessari i suoi aiutanti: una volta completato, le attività vengono cancellate e le registrazioni e gli abbonamenti vengono rilasciati.
- FunRunning non è un indice di gestione. GetScriptsList e GetScriptState descrivono lanci di file indipendenti; la richiamata locale non riceve un indice separato.
- L'errore di callback viene passato allo script principale al controllo successivo. I loop WaitAsync, UO.Wait e C# strumentati supportano la pausa, l'annullamento e l'elaborazione della coda degli eventi.

<a name="entry-api-uo-funrunning-file-c-caricati"></a>
### File C# caricati

Oltre ai delegati locali, l'attuale gestore supporta voci C# caricate esplicitamente con una chiave come Child.csx::Main. SubExists e FunRunning accettano tale chiave; CallSub esegue il file senza Args e Exec("exec Child.csx::Main 'north gate' 42") passa Args. La chiave con spazi è racchiusa tra virgolette all'interno di Exec. È accettabile un nome breve univoco, un nome ambiguo non seleziona un file casuale. La registrazione locale ha la precedenza. Il lancio di un file ottiene il proprio contesto e la propria durata nel mondo/manager attuale; i delegati locali appartengono all'esecuzione che li ha registrati.

<a name="entry-api-uo-funrunning-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-funrunning-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
RegisterRoutine("Hello", async () => await WaitAsync(100));
UO.CallSub("Hello");
UO.Print("Running flag: " + UO.FunRunning("Hello"));
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-funrunning-1-esegui-osservatore-registrato-senza-sovrapposizione---script-diretto"></a>
#### 1. Esegui osservatore registrato senza sovrapposizione - script diretto

**Parametri e flusso di esecuzione:**

- Innanzitutto, RegisterRoutine associa il nome alla funzione C#. FunRunning controlla il compito di questa esecuzione, inclusa la pausa. Lo script principale rimane attivo fino al completamento dell'helper.

```csharp
var registration = RegisterRoutine("WeightWatch", WatchWeight);
if (UO.FunRunning("WeightWatch") == 0) UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

async Task WatchWeight()
{
    for (int sample = 0; sample < 3; sample++)
    {
        UO.Print($"Weight: {UO.Weight()}");
        await WaitAsync(250);
    }
}
```

<a name="entry-api-uo-funrunning-2-attendi-il-completamento-e-leggi-il-risultato-del-lavoro-in-background---funzione-script"></a>
#### 2. Attendi il completamento e leggi il risultato del lavoro in background - funzione script

**Parametri e flusso di esecuzione:**

- Il delegato asincrono modifica il contatore condiviso tramite `Interlocked`. Dopo FunRunning=0 il risultato viene letto attraverso `Volatile`. Questa è una richiamata locale; non ha un indice separato GetScriptsList.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int completed = 0;
    var registration = RegisterRoutine("Worker", async () =>
    {
        await WaitAsync(150);
        Interlocked.Exchange(ref completed, 1);
    });
    UO.CallSub("Worker");
    UO.Print($"Worker active: {UO.FunRunning("Worker") != 0}");
    while (UO.FunRunning("Worker") != 0)
        await WaitAsync(25);
    return Volatile.Read(ref completed) == 1;
    return null;
}
```

<a name="entry-api-uo-funrunning-3-annulla-lhelper-asincrono-registrato---classe-di-script"></a>
#### 3. Annulla l'helper asincrono registrato - classe di script

**Parametri e flusso di esecuzione:**

- Terminate seleziona l'attività registrata dell'esecuzione corrente. In attesa che WaitAsync utilizzi il suo token di cancellazione. `finally` esegue la pulizia; non sono consentite ulteriori azioni di gioco dell'attività annullata.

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
        int cleanupDone = 0;
        var registration = RegisterRoutine("Worker", async () =>
        {
            try
            {
                await WaitAsync(5000);
            }
            finally
            {
                Interlocked.Exchange(ref cleanupDone, 1);
            }
        });
        UO.CallSub("Worker");
        await WaitAsync(100);
        if (UO.FunRunning("Worker") != 0)
            UO.Terminate("Worker");
        while (UO.FunRunning("Worker") != 0)
            await WaitAsync(25);
        while (Volatile.Read(ref cleanupDone) == 0)
            await WaitAsync(25);
        return true;
        return null;
    }

    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-funrunning-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-funrunning-uofunrunningsubrutinename--uofunrunningstring"></a>
#### `UO.FunRunning(subrutineName)` — `UO.FunRunning(String)`

**Parametri:** `subrutineName` (String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](IT-Runtime-Helpers-7#helper-70d5a8bfb8058b88).
- [`InjectionScript.Runtime.InjectionApiUO.FunRunning`](IT-Runtime-Helpers-E#helper-e59ef452343e10c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning`](IT-Runtime-Helpers-5#helper-5e623a5fe213fe14): `bridge.FunRunning(subrutineName)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "FunRunning":
                string runningName = Convert.ToString(arguments[0]) ?? "";
                result = IsRunning(runningName) || events is ICSharpScriptHost runningHost && runningHost.IsCSharpScriptRunning(runningName) ? 1 : 0;
                return true;
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FunRunning(string subrutineName) => bridge.FunRunning(subrutineName) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistclear"></a>

[Українська](UO-Commands-10#entry-api-uo-glistclear) · [Русский](RU-UO-Commands-10#entry-api-uo-glistclear) · [English](EN-UO-Commands-08#entry-api-uo-glistclear) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistclear) · [Français](FR-UO-Commands-09#entry-api-uo-glistclear) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistclear) · [Español](ES-UO-Commands-08#entry-api-uo-glistclear) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-glistclear) · [日本語](JA-UO-Commands-09#entry-api-uo-glistclear) · [한국어](KO-UO-Commands-09#entry-api-uo-glistclear)

<a name="entry-api-uo-glistclear-uoglistclear"></a>
## UO.GListClear

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-glistclear-firme-c"></a>
### Firme C

```csharp
void UO.GListClear();
```

Cancella l'intero elenco temporaneo prima di una nuova serie di azioni.

<a name="entry-api-uo-glistclear-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-glistclear-valore-restituito"></a>
### Valore restituito

void - nessun risultato. Dopo la cancellazione, GListSize() restituisce 0.

<a name="entry-api-uo-glistclear-comportamento"></a>
### Comportamento

- L'elenco appartiene all'istanza di runtime. Altre esecuzioni di script hanno i propri elenchi. GList non è un archivio condiviso tra profili; questi comandi non scrivono un file e non entrano in uno stato di profilo salvato. Il nuovo runtime riceve un elenco vuoto. Inoltre non è var/dichiarazione di variabile e non UO.SetGlobal.
- Il nuovo nome viene aggiunto alla fine. La ripetizione di un nome senza distinzione tra maiuscole e minuscole sostituisce il significato e l'ortografia del nome nella posizione originale. La lettura non cancella nulla. Non è possibile cancellare o aggiungere record nel mezzo di una ricerca se sono necessari indici stabili.
- Le operazioni sono locali: nessun pacchetto, nessuna ricerca di oggetti, nessuna latenza. Set/Get searches for the name sequentially; for larger sets use Dictionary. Non esiste un comando separato per eliminare una chiave in questa famiglia; Clear clears all entries.

<a name="entry-api-uo-glistclear-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-glistclear-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="entry-api-uo-glistclear-1-glistclear---1---sceneggiatura-diretta"></a>
#### 1. GListClear - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cancella rimuove entrambe le regole, Dimensione conferma il vuoto. Gli oggetti del personaggio rimangono al loro posto.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistclear-2-glistclear--2--funzione-di-script"></a>
#### 2. GListClear — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Le vecchie regole vengono rimosse prima che venga aggiunto il minerale; la ricerca mostra solo la nuova regola con graphic 0x19B9.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistclear-3-glistclear---3---classe-dello-scenario"></a>
#### 3. GListClear - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Un numero precedentemente letto e mantenuto rimane disponibile dopo che l'elenco viene cancellato. L'elenco contiene già voci 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistclear-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-glistclear-uoglistclear--uoglistclear"></a>
#### `UO.GListClear()` — `UO.GListClear()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GListClear`](IT-Runtime-Helpers-0#helper-0185522eca3ac0ef).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistget"></a>

[Українська](UO-Commands-10#entry-api-uo-glistget) · [Русский](RU-UO-Commands-10#entry-api-uo-glistget) · [English](EN-UO-Commands-08#entry-api-uo-glistget) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistget) · [Français](FR-UO-Commands-09#entry-api-uo-glistget) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistget) · [Español](ES-UO-Commands-08#entry-api-uo-glistget) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-glistget) · [日本語](JA-UO-Commands-09#entry-api-uo-glistget) · [한국어](KO-UO-Commands-09#entry-api-uo-glistget)

<a name="entry-api-uo-glistget-uoglistget"></a>
## UO.GListGet

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-glistget-firme-c"></a>
### Firme C

```csharp
dynamic UO.GListGet(object? nameValue);
```

Legge un valore da un elenco temporaneo in base al nome della regola o del contatore.

<a name="entry-api-uo-glistget-parametri"></a>
### Parametri

- `nameValue` — object? viene convertito in una stringa. I nomi vengono confrontati senza distinzione tra maiuscole e minuscole: "bendaggio" e "BANDAGE" sono una chiave. Si consiglia un nome di stringa non vuoto; è accettabile anche un nome vuoto.

<a name="entry-api-uo-glistget-valore-restituito"></a>
### Valore restituito

object? — valore salvato con lo stesso tipo. Se non è presente alcun tasto, int 0. Il 0 conservato è indistinguibile dall'assente GListGet; controlla i nomi

<a name="entry-api-uo-glistget-comportamento"></a>
### Comportamento

- L'elenco appartiene all'istanza di runtime. Altre esecuzioni di script hanno i propri elenchi. GList non è un archivio condiviso tra profili; questi comandi non scrivono un file e non entrano in uno stato di profilo salvato. Il nuovo runtime riceve un elenco vuoto. Inoltre non è var/dichiarazione di variabile e non UO.SetGlobal.
- Il nuovo nome viene aggiunto alla fine. La ripetizione di un nome senza distinzione tra maiuscole e minuscole sostituisce il significato e l'ortografia del nome nella posizione originale. La lettura non cancella nulla. Non è possibile cancellare o aggiungere record nel mezzo di una ricerca se sono necessari indici stabili.
- Le operazioni sono locali: nessun pacchetto, nessuna ricerca di oggetti, nessuna latenza. Set/Get searches for the name sequentially; for larger sets use Dictionary. Non esiste un comando separato per eliminare una chiave in questa famiglia; Clear clears all entries.

<a name="entry-api-uo-glistget-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-glistget-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-glistget-1-glistget---1---sceneggiatura-diretta"></a>
#### 1. GListGet - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- BANDAGE trova la chiave della benda. 0x0E21 - graphic benda, non la sua unica serial.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistget-2-glistget--2--funzione-di-script"></a>
#### 2. GListGet — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- La funzione completa HasEntry scorre i nomi; quindi 0 in elaborato è diverso da mancante. Per le chiavi proprie, qui vengono utilizzati i nomi ASCII.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistget-3-glistget---3---classe-dello-scenario"></a>
#### 3. GListGet - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ritardo: numero di millisecondi; UO.Wait viene chiamato solo per un valore compreso nell'intervallo 50–5000. L'esempio attende 350 ms.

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistget-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-glistget-uoglistgetnamevalue--uoglistgetany"></a>
#### `UO.GListGet(nameValue)` — `UO.GListGet(Any)`

**Parametri:** `nameValue` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GListGet`](IT-Runtime-Helpers-0#helper-07e0ea2a2ee1cbee).
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistposname"></a>

[Українська](UO-Commands-10#entry-api-uo-glistposname) · [Русский](RU-UO-Commands-10#entry-api-uo-glistposname) · [English](EN-UO-Commands-08#entry-api-uo-glistposname) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistposname) · [Français](FR-UO-Commands-09#entry-api-uo-glistposname) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistposname) · [Español](ES-UO-Commands-08#entry-api-uo-glistposname) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-glistposname) · [日本語](JA-UO-Commands-09#entry-api-uo-glistposname) · [한국어](KO-UO-Commands-09#entry-api-uo-glistposname)

<a name="entry-api-uo-glistposname-uoglistposname"></a>
## UO.GListPosName

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-glistposname-firme-c"></a>
### Firme C

```csharp
string UO.GListPosName(object? index);
```

Legge il nome del record in base alla sua posizione per enumerare le regole.

<a name="entry-api-uo-glistposname-parametri"></a>
### Parametri

- `index` - int: indice da 0 a GListSize()-1 compreso. Non è serial, graphic o il numero di unità nello stack.

<a name="entry-api-uo-glistposname-valore-restituito"></a>
### Valore restituito

string è il nome nell'ultima forma registrata del registro. L'indice non valido restituisce ""; anche una chiave vuota restituisce "".

<a name="entry-api-uo-glistposname-comportamento"></a>
### Comportamento

- L'elenco appartiene all'istanza di runtime. Altre esecuzioni di script hanno i propri elenchi. GList non è un archivio condiviso tra profili; questi comandi non scrivono un file e non entrano in uno stato di profilo salvato. Il nuovo runtime riceve un elenco vuoto. Inoltre non è var/dichiarazione di variabile e non UO.SetGlobal.
- Il nuovo nome viene aggiunto alla fine. La ripetizione di un nome senza distinzione tra maiuscole e minuscole sostituisce il significato e l'ortografia del nome nella posizione originale. La lettura non cancella nulla. Non è possibile cancellare o aggiungere record nel mezzo di una ricerca se sono necessari indici stabili.
- Le operazioni sono locali: nessun pacchetto, nessuna ricerca di oggetti, nessuna latenza. Set/Get searches for the name sequentially; for larger sets use Dictionary. Non esiste un comando separato per eliminare una chiave in questa famiglia; Clear clears all entries.

<a name="entry-api-uo-glistposname-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-glistposname-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="entry-api-uo-glistposname-1-glistposname---1---sceneggiatura-diretta"></a>
#### 1. GListPosName - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- L'indice 0 indica la prima regola. Prima della lettura si controlla che la lista non sia vuota.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposname-2-glistposname--2--funzione-di-script"></a>
#### 2. GListPosName — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- HasEntry restituisce true per un contatore zero registrato e false per un nome mancante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposname-3-glistposname---3---classe-dello-scenario"></a>
#### 3. GListPosName - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Ripetendo BANDAGE si modifica l'ortografia del nome in prima posizione; l'oro rimane secondo.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistposname-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-glistposname-uoglistposnameindex--uoglistposnameinteger"></a>
#### `UO.GListPosName(index)` — `UO.GListPosName(Integer)`

**Parametri:** `index` (Integer)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosName`](IT-Runtime-Helpers-1#helper-149313f30e67ae7e).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistposvalue"></a>

[Українська](UO-Commands-10#entry-api-uo-glistposvalue) · [Русский](RU-UO-Commands-10#entry-api-uo-glistposvalue) · [English](EN-UO-Commands-08#entry-api-uo-glistposvalue) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistposvalue) · [Français](FR-UO-Commands-09#entry-api-uo-glistposvalue) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistposvalue) · [Español](ES-UO-Commands-08#entry-api-uo-glistposvalue) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-glistposvalue) · [日本語](JA-UO-Commands-09#entry-api-uo-glistposvalue) · [한국어](KO-UO-Commands-09#entry-api-uo-glistposvalue)

<a name="entry-api-uo-glistposvalue-uoglistposvalue"></a>
## UO.GListPosValue

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-glistposvalue-firme-c"></a>
### Firme C

```csharp
dynamic UO.GListPosValue(object? index);
```

Legge il valore di una voce per posizione, ad esempio graphic, da un elenco precompilato.

<a name="entry-api-uo-glistposvalue-parametri"></a>
### Parametri

- `index` - int: indice da 0 a GListSize()-1 compreso. Non è serial, graphic o il numero di unità nello stack.

<a name="entry-api-uo-glistposvalue-valore-restituito"></a>
### Valore restituito

object? — valore con tipo conservato; l'indice non valido restituisce int 0. Controlla i confini, poiché vero 0 è accettabile.

<a name="entry-api-uo-glistposvalue-comportamento"></a>
### Comportamento

- L'elenco appartiene all'istanza di runtime. Altre esecuzioni di script hanno i propri elenchi. GList non è un archivio condiviso tra profili; questi comandi non scrivono un file e non entrano in uno stato di profilo salvato. Il nuovo runtime riceve un elenco vuoto. Inoltre non è var/dichiarazione di variabile e non UO.SetGlobal.
- Il nuovo nome viene aggiunto alla fine. La ripetizione di un nome senza distinzione tra maiuscole e minuscole sostituisce il significato e l'ortografia del nome nella posizione originale. La lettura non cancella nulla. Non è possibile cancellare o aggiungere record nel mezzo di una ricerca se sono necessari indici stabili.
- Le operazioni sono locali: nessun pacchetto, nessuna ricerca di oggetti, nessuna latenza. Set/Get searches for the name sequentially; for larger sets use Dictionary. Non esiste un comando separato per eliminare una chiave in questa famiglia; Clear clears all entries.

<a name="entry-api-uo-glistposvalue-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-glistposvalue-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-glistposvalue-1-glistposvalue---1---sceneggiatura-diretta"></a>
#### 1. GListPosValue - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- L'indice 1 seleziona la seconda regola oro. Il controllo dei limiti precede la lettura del valore.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposvalue-2-glistposvalue--2--funzione-di-script"></a>
#### 2. GListPosValue — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- La forza bruta cerca la benda graphic nelle regole, non l'oggetto nel mondo; non vengono inviate richieste di gioco.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposvalue-3-glistposvalue---3---classe-dello-scenario"></a>
#### 3. GListPosValue - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- L'indice 0 esiste, quindi il valore 0 è un contatore valido; controllare il valore per non null sarebbe un errore qui.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistposvalue-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-glistposvalue-uoglistposvalueindex--uoglistposvalueinteger"></a>
#### `UO.GListPosValue(index)` — `UO.GListPosValue(Integer)`

**Parametri:** `index` (Integer)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosValue`](IT-Runtime-Helpers-A#helper-ae7ded435b32a801).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistset"></a>

[Українська](UO-Commands-10#entry-api-uo-glistset) · [Русский](RU-UO-Commands-10#entry-api-uo-glistset) · [English](EN-UO-Commands-08#entry-api-uo-glistset) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistset) · [Français](FR-UO-Commands-09#entry-api-uo-glistset) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistset) · [Español](ES-UO-Commands-08#entry-api-uo-glistset) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-glistset) · [日本語](JA-UO-Commands-09#entry-api-uo-glistset) · [한국어](KO-UO-Commands-09#entry-api-uo-glistset)

<a name="entry-api-uo-glistset-uoglistset"></a>
## UO.GListSet

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-glistset-firme-c"></a>
### Firme C

```csharp
void UO.GListSet(object? nameValue, object? value);
```

Scrive un valore denominato in un elenco temporaneo: ad esempio, graphic regole di bottino o contatore di oggetti elaborati.

<a name="entry-api-uo-glistset-parametri"></a>
### Parametri

- `nameValue` — object? viene convertito in una stringa. I nomi vengono confrontati senza distinzione tra maiuscole e minuscole: "bendaggio" e "BANDAGE" sono una chiave. Si consiglia un nome di stringa non vuoto; è accettabile anche un nome vuoto.

<a name="entry-api-uo-glistset-valore-restituito"></a>
### Valore restituito

void - nessun risultato; un comando separato, senza assegnazione.

<a name="entry-api-uo-glistset-comportamento"></a>
### Comportamento

- L'elenco appartiene all'istanza di runtime. Altre esecuzioni di script hanno i propri elenchi. GList non è un archivio condiviso tra profili; questi comandi non scrivono un file e non entrano in uno stato di profilo salvato. Il nuovo runtime riceve un elenco vuoto. Inoltre non è var/dichiarazione di variabile e non UO.SetGlobal.
- Il nuovo nome viene aggiunto alla fine. La ripetizione di un nome senza distinzione tra maiuscole e minuscole sostituisce il significato e l'ortografia del nome nella posizione originale. La lettura non cancella nulla. Non è possibile cancellare o aggiungere record nel mezzo di una ricerca se sono necessari indici stabili.
- Le operazioni sono locali: nessun pacchetto, nessuna ricerca di oggetti, nessuna latenza. Set/Get searches for the name sequentially; for larger sets use Dictionary. Non esiste un comando separato per eliminare una chiave in questa famiglia; Clear clears all entries.

<a name="entry-api-uo-glistset-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-glistset-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="entry-api-uo-glistset-1-glistset---1---sceneggiatura-diretta"></a>
#### 1. GListSet - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- benda e oro sono i nomi delle regole, i numeri sono graphic. BANDAGE sostituisce la prima voce, non ne crea una terza; l'output mostra l'ordine.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistset-2-glistset--2--funzione-di-script"></a>
#### 2. GListSet — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- elaborato inizia con 0. Tre passi incrementano il contatore memorizzato a 3; gli oggetti del gioco non si spostano qui.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

<a name="entry-api-uo-glistset-3-glistset---3---classe-dello-scenario"></a>
#### 3. GListSet - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- modalità - stringa, limite - numero 2. La modalità seleziona il ramo, il numero limita l'elaborazione a due passaggi.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistset-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-glistset-uoglistsetnamevalue-value--uoglistsetanyany"></a>
#### `UO.GListSet(nameValue, value)` — `UO.GListSet(Any,Any)`

**Parametri:** `nameValue` (Any), `value` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSet`](IT-Runtime-Helpers-C#helper-c6196ee8d35de5e7).
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistsize"></a>

[Українська](UO-Commands-10#entry-api-uo-glistsize) · [Русский](RU-UO-Commands-10#entry-api-uo-glistsize) · [English](EN-UO-Commands-08#entry-api-uo-glistsize) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistsize) · [Français](FR-UO-Commands-09#entry-api-uo-glistsize) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistsize) · [Español](ES-UO-Commands-08#entry-api-uo-glistsize) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-glistsize) · [日本語](JA-UO-Commands-09#entry-api-uo-glistsize) · [한국어](KO-UO-Commands-09#entry-api-uo-glistsize)

<a name="entry-api-uo-glistsize-uoglistsize"></a>
## UO.GListSize

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-glistsize-firme-c"></a>
### Firme C

```csharp
int UO.GListSize();
```

Conta le voci denominate in un elenco temporaneo per verificare la presenza di vuoti o limitare la forza bruta.

<a name="entry-api-uo-glistsize-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-glistsize-valore-restituito"></a>
### Valore restituito

int >= 0 — il numero di nomi univoci, non il numero di elementi o unità nelle pile.

<a name="entry-api-uo-glistsize-comportamento"></a>
### Comportamento

- L'elenco appartiene all'istanza di runtime. Altre esecuzioni di script hanno i propri elenchi. GList non è un archivio condiviso tra profili; questi comandi non scrivono un file e non entrano in uno stato di profilo salvato. Il nuovo runtime riceve un elenco vuoto. Inoltre non è var/dichiarazione di variabile e non UO.SetGlobal.
- Il nuovo nome viene aggiunto alla fine. La ripetizione di un nome senza distinzione tra maiuscole e minuscole sostituisce il significato e l'ortografia del nome nella posizione originale. La lettura non cancella nulla. Non è possibile cancellare o aggiungere record nel mezzo di una ricerca se sono necessari indici stabili.
- Le operazioni sono locali: nessun pacchetto, nessuna ricerca di oggetti, nessuna latenza. Set/Get searches for the name sequentially; for larger sets use Dictionary. Non esiste un comando separato per eliminare una chiave in questa famiglia; Clear clears all entries.

<a name="entry-api-uo-glistsize-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-glistsize-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="entry-api-uo-glistsize-1-glistsize---1---sceneggiatura-diretta"></a>
#### 1. GListSize - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Un set vuoto interrompe la procedura prima che le regole vengano elaborate.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistsize-2-glistsize--2--funzione-di-script"></a>
#### 2. GListSize — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Le due regole vengono iterate sugli indici 0 e 1; la condizione i < Size non consente l'accesso all'indice 2.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistsize-3-glistsize---3---classe-dello-scenario"></a>
#### 3. GListSize - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- La sostituzione BANDAGE non aumenta il numero di nomi; prima e dopo La dimensione è 2.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistsize-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-glistsize-uoglistsize--uoglistsize"></a>
#### `UO.GListSize()` — `UO.GListSize()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSize`](IT-Runtime-Helpers-D#helper-d377d3de4a07781d).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gameserveripstring"></a>

[Українська](UO-Commands-10#entry-api-uo-gameserveripstring) · [Русский](RU-UO-Commands-10#entry-api-uo-gameserveripstring) · [English](EN-UO-Commands-08#entry-api-uo-gameserveripstring) · [Deutsch](DE-UO-Commands-08#entry-api-uo-gameserveripstring) · [Français](FR-UO-Commands-09#entry-api-uo-gameserveripstring) · [Italiano](IT-UO-Commands-08#entry-api-uo-gameserveripstring) · [Español](ES-UO-Commands-08#entry-api-uo-gameserveripstring) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-gameserveripstring) · [日本語](JA-UO-Commands-09#entry-api-uo-gameserveripstring) · [한국어](KO-UO-Commands-09#entry-api-uo-gameserveripstring)

<a name="entry-api-uo-gameserveripstring-uogameserveripstring"></a>
## UO.GameServerIPString

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-gameserveripstring-firme-c"></a>
### Firme C

```csharp
dynamic UO.GameServerIPString();
```

Legge l'indirizzo del server configurato dalle impostazioni globali del client.

<a name="entry-api-uo-gameserveripstring-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-gameserveripstring-valore-restituito"></a>
### Valore restituito

string — Impostazioni.GlobalSettings.IP o una stringa vuota se non è presente alcun valore.

<a name="entry-api-uo-gameserveripstring-comportamento"></a>
### Comportamento

- GameServerAddress nel bridge corrente legge l'impostazione globale IP. Questa non è una richiesta DNS/network, né controlla l'indirizzo effettivo del peer; una sessione del gestore può avere i propri parametri di connessione.

<a name="entry-api-uo-gameserveripstring-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-gameserveripstring-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GameServerIPString();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gameserveripstring-1-leggi-lindirizzo---script-diretto"></a>
#### 1. Leggi l'indirizzo - script diretto

**Parametri e flusso di esecuzione:**

- Viene restituita l'impostazione globale corrente IP.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

<a name="entry-api-uo-gameserveripstring-2-verifica-lindirizzo-vuoto---funzione-script"></a>
#### 2. Verifica l'indirizzo vuoto - funzione script

**Parametri e flusso di esecuzione:**

- Un valore vuoto indica nessuna configurazione e non un errore di rete misurato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gameserveripstring-3-salva-istantanea-classe-di-script"></a>
#### 3. Salva istantanea: classe di script

**Parametri e flusso di esecuzione:**

- La variabile memorizza la stringa ottenuta dalla prima chiamata.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gameserveripstring-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-gameserveripstring-uogameserveripstring--uogameserveripstring"></a>
#### `UO.GameServerIPString()` — `UO.GameServerIPString()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-B#helper-b50592c00ec700c3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](IT-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getarstatus"></a>

[Українська](UO-Commands-10#entry-api-uo-getarstatus) · [Русский](RU-UO-Commands-10#entry-api-uo-getarstatus) · [English](EN-UO-Commands-08#entry-api-uo-getarstatus) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getarstatus) · [Français](FR-UO-Commands-09#entry-api-uo-getarstatus) · [Italiano](IT-UO-Commands-08#entry-api-uo-getarstatus) · [Español](ES-UO-Commands-08#entry-api-uo-getarstatus) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getarstatus) · [日本語](JA-UO-Commands-09#entry-api-uo-getarstatus) · [한국어](KO-UO-Commands-09#entry-api-uo-getarstatus)

<a name="entry-api-uo-getarstatus-uogetarstatus"></a>
## UO.GetARStatus

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getarstatus-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetARStatus();
```

Legge il flag per la riconnessione automatica della sessione del gestore corrente o del client globale.

<a name="entry-api-uo-getarstatus-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getarstatus-valore-restituito"></a>
### Valore restituito

int 1 — la riconnessione automatica è abilitata; 0 — disabilitato.

<a name="entry-api-uo-getarstatus-comportamento"></a>
### Comportamento

- SessionControl.AutoReconnect ha la priorità. Se manca SessionControl, viene utilizzato Impostazioni.GlobalSettings.Riconnetti. Si tratta di un'impostazione, non dello stato della connessione corrente o del numero di tentativi.

<a name="entry-api-uo-getarstatus-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getarstatus-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetARStatus();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getarstatus-1-impostazioni-di-lettura-script-diretto"></a>
#### 1. Impostazioni di lettura: script diretto

**Parametri e flusso di esecuzione:**

- La lettura non si connette.

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-getarstatus-2-mappa-su-connessione---funzione-script"></a>
#### 2. Mappa su connessione - Funzione script

**Parametri e flusso di esecuzione:**

- L'impostazione AR e la connessione effettiva sono due valori separati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.GetARStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(enabled) + " " + Convert.ToString(online));
    return null;
}
```

<a name="entry-api-uo-getarstatus-3-connessione-manuale-quando-ar-è-spento---classe-scenario"></a>
#### 3. Connessione manuale quando AR è spento - classe scenario

**Parametri e flusso di esecuzione:**

- Connect consentito manualmente quando la riconnessione automatica è disabilitata.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.GetARStatus() == 0) && !(Truth(UO.Connected())))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getarstatus-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getarstatus-uogetarstatus--uogetarstatus"></a>
#### `UO.GetARStatus()` — `UO.GetARStatus()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-7#helper-75e69258751b6f16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](IT-Runtime-Helpers-9#helper-9f6ecc1ff0f77a59): `bridge.GetAutoReconnect()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getabilityid"></a>

[Українська](UO-Commands-10#entry-api-uo-getabilityid) · [Русский](RU-UO-Commands-10#entry-api-uo-getabilityid) · [English](EN-UO-Commands-08#entry-api-uo-getabilityid) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getabilityid) · [Français](FR-UO-Commands-09#entry-api-uo-getabilityid) · [Italiano](IT-UO-Commands-08#entry-api-uo-getabilityid) · [Español](ES-UO-Commands-08#entry-api-uo-getabilityid) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getabilityid) · [日本語](JA-UO-Commands-09#entry-api-uo-getabilityid) · [한국어](KO-UO-Commands-09#entry-api-uo-getabilityid)

<a name="entry-api-uo-getabilityid-uogetabilityid"></a>
## UO.GetAbilityID

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getabilityid-firme-c"></a>
### Firme C

```csharp
int UO.GetAbilityID(object? abilityName);
```

Risolve il nome dell'abilità dell'arma o la stringa numerica nella directory del client ID.

<a name="entry-api-uo-getabilityid-parametri"></a>
### Parametri

- `abilityName` - string: nome AbilityData, enum Nome abilità o decimale ID. Gli spazi/la punteggiatura vengono rimossi durante il confronto dei nomi e non fanno distinzione tra maiuscole e minuscole.

<a name="entry-api-uo-getabilityid-valore-restituito"></a>
### Valore restituito

int 1..AbilityData.Abilities.Length - abilità conosciuta; 0 è un nome sconosciuto, una stringa normalizzata vuota o un numero ID esterno alla directory.

<a name="entry-api-uo-getabilityid-comportamento"></a>
### Comportamento

- ResolveClassicUOAbilityId prima analizza l'int decimale, quindi confronta la directory normalizzata e i nomi enum. Il comando non attiva l'abilità né verifica la compatibilità con l'arma corrente.

<a name="entry-api-uo-getabilityid-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getabilityid-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetAbilityID("Armor Ignore");
UO.Print("GetAbilityID: " + Convert.ToString(result));
```

<a name="entry-api-uo-getabilityid-1-risolvi-nome---script-diretto"></a>
#### 1. Risolvi nome - script diretto

**Parametri e flusso di esecuzione:**

- Il numero rappresenta il ID del catalogo, non l'uso dell'abilità.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

<a name="entry-api-uo-getabilityid-2-stringa-numerica---funzione-script"></a>
#### 2. Stringa numerica - Funzione script

**Parametri e flusso di esecuzione:**

- La linea 1 attraversa il percorso numerico del risolutore.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

<a name="entry-api-uo-getabilityid-3-nome-sconosciuto-classe-di-script"></a>
#### 3. Nome sconosciuto: classe di script

**Parametri e flusso di esecuzione:**

- Un nome mancante restituisce 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getabilityid-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getabilityid-uogetabilityidabilityname--uogetabilityidstring"></a>
#### `UO.GetAbilityID(abilityName)` — `UO.GetAbilityID(String)`

**Parametri:** `abilityName` (String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetAbilityID`](IT-Runtime-Helpers-0#helper-0e5061fdd3cabbf7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](IT-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getabilityname"></a>

[Українська](UO-Commands-10#entry-api-uo-getabilityname) · [Русский](RU-UO-Commands-10#entry-api-uo-getabilityname) · [English](EN-UO-Commands-08#entry-api-uo-getabilityname) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getabilityname) · [Français](FR-UO-Commands-09#entry-api-uo-getabilityname) · [Italiano](IT-UO-Commands-08#entry-api-uo-getabilityname) · [Español](ES-UO-Commands-08#entry-api-uo-getabilityname) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getabilityname) · [日本語](JA-UO-Commands-09#entry-api-uo-getabilityname) · [한국어](KO-UO-Commands-09#entry-api-uo-getabilityname)

<a name="entry-api-uo-getabilityname-uogetabilityname"></a>
## UO.GetAbilityName

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getabilityname-firme-c"></a>
### Firme C

```csharp
string UO.GetAbilityName(object? abilityId);
```

Restituisce il nome dell'abilità di un'arma dalla sua directory ID.

<a name="entry-api-uo-getabilityname-parametri"></a>
### Parametri

- `abilityId` - int: l'indicizzazione ID inizia con 1; il ponte dice AbilityData.Abilità[abilityId-1].

<a name="entry-api-uo-getabilityname-valore-restituito"></a>
### Valore restituito

string nome della directory. Per ID inferiore a 1 o maggiore della lunghezza della directory, viene restituita una stringa vuota.

<a name="entry-api-uo-getabilityname-comportamento"></a>
### Comportamento

- La lettura è locale e non attiva l'abilità. ID del catalogo non significa che l'abilità sia presente nell'arma attuale.

<a name="entry-api-uo-getabilityname-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getabilityname-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetAbilityName(1);
UO.Print("GetAbilityName: " + Convert.ToString(result));
```

<a name="entry-api-uo-getabilityname-1-nome-scrittura-diretta"></a>
#### 1. Nome: scrittura diretta

**Parametri e flusso di esecuzione:**

- ID 1 corrisponde al primo elemento della directory.

```csharp
var name = UO.GetAbilityName(1);
UO.Print(name);
```

<a name="entry-api-uo-getabilityname-2-risoluzione-inversa---funzione-script"></a>
#### 2. Risoluzione inversa - funzione script

**Parametri e flusso di esecuzione:**

- Il nome viene restituito in base a ID trovato dal risolutore.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetAbilityID("Armor Ignore");
    if (Truth(id > 0))
    {
        UO.Print(UO.GetAbilityName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getabilityname-3-id-non-valido-classe-di-script"></a>
#### 3. ID non valido: classe di script

**Parametri e flusso di esecuzione:**

- ID 0 restituisce una stringa di lunghezza 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = UO.GetAbilityName(0);
        UO.Print(Convert.ToString(Len(name)));
        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getabilityname-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getabilityname-uogetabilitynameabilityid--uogetabilitynameinteger"></a>
#### `UO.GetAbilityName(abilityId)` — `UO.GetAbilityName(Integer)`

**Parametri:** `abilityId` (Integer)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetAbilityName`](IT-Runtime-Helpers-9#helper-9002e05dbd940310).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName`](IT-Runtime-Helpers-B#helper-b4d930f8bd468b22): `bridge.GetAbilityName(abilityId)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getactiveability"></a>

[Українська](UO-Commands-10#entry-api-uo-getactiveability) · [Русский](RU-UO-Commands-10#entry-api-uo-getactiveability) · [English](EN-UO-Commands-08#entry-api-uo-getactiveability) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getactiveability) · [Français](FR-UO-Commands-09#entry-api-uo-getactiveability) · [Italiano](IT-UO-Commands-08#entry-api-uo-getactiveability) · [Español](ES-UO-Commands-08#entry-api-uo-getactiveability) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getactiveability) · [日本語](JA-UO-Commands-09#entry-api-uo-getactiveability) · [한국어](KO-UO-Commands-09#entry-api-uo-getactiveability)

<a name="entry-api-uo-getactiveability-uogetactiveability"></a>
## UO.GetActiveAbility

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getactiveability-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetActiveAbility();
```

Legge il nome dell'abilità di combattimento attivata del tuo personaggio.

<a name="entry-api-uo-getactiveability-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getactiveability-valore-restituito"></a>
### Valore restituito

string è il nome inglese dell'abilità attivata, ad esempio Armor Ignore. Stringa "0" se nessuna abilità è attivata o manca un personaggio. Questa non è un'abilità int 0, né un'abilità ID, né è una conferma di un colpo andato a segno.

<a name="entry-api-uo-getactiveability-comportamento"></a>
### Comportamento

- Vengono letti i flag PrimaryAbility/SecondaryAbility del carattere corrente. Se entrambi sono attivi, viene scelta l'abilità primaria. Il contrassegno dell'attività viene rimosso dal numero prima che venga cercato il nome.
- I dati vengono letti localmente; il getter stesso non attiva l'abilità e non consuma mana. Dopo l'attacco, il server può rimuovere l'attivazione.

<a name="entry-api-uo-getactiveability-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getactiveability-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetActiveAbility();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getactiveability-1-mostra-abilità-attiva---script-diretto"></a>
#### 1. Mostra abilità attiva - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti; viene letto il carattere del client corrente.
- Se non c'è attivazione viene stampata la stringa 0.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

<a name="entry-api-uo-getactiveability-2-attiva-unabilità-primaria-solo-se-non-ce-nè-una-attiva-funzione-script"></a>
#### 2. Attiva un'abilità primaria solo se non ce n'è una attiva: funzione script

**Parametri e flusso di esecuzione:**

- Il confronto viene effettuato con la stringa 0. UsePrimaryAbility viene chiamato separatamente.
- Questa è una richiesta di attivazione, non la prova di un attacco riuscito. La disponibilità dipende dalle armi e dalle regole del server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getactiveability-3-converti-nome-in-id-abilità---classe-di-script"></a>
#### 3. Converti nome in ID Abilità - Classe di script

**Parametri e flusso di esecuzione:**

- GetAbilityID riceve il nome restituito dal getter.
- L'abilità ID non è l'arma o il personaggio serial. Innanzitutto è esclusa l’assenza di un’abilità attiva.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getactiveability-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getactiveability-uogetactiveability--uogetactiveability"></a>
#### `UO.GetActiveAbility()` — `UO.GetActiveAbility()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-6#helper-6813cf6c5db7e5e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`](IT-Runtime-Helpers-5#helper-5f723db2a74adbab): `bridge.GetActiveAbility()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getalive"></a>

[Українська](UO-Commands-10#entry-api-uo-getalive) · [Русский](RU-UO-Commands-10#entry-api-uo-getalive) · [English](EN-UO-Commands-08#entry-api-uo-getalive) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getalive) · [Français](FR-UO-Commands-09#entry-api-uo-getalive) · [Italiano](IT-UO-Commands-08#entry-api-uo-getalive) · [Español](ES-UO-Commands-09#entry-api-uo-getalive) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getalive) · [日本語](JA-UO-Commands-09#entry-api-uo-getalive) · [한국어](KO-UO-Commands-09#entry-api-uo-getalive)

<a name="entry-api-uo-getalive-uogetalive"></a>
## UO.GetAlive

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getalive-firme-c"></a>
### Firme C

```csharp
int UO.GetAlive();
int UO.GetAlive(object? value);
```

Verifica la presenza di un oggetto senza segno di morte.

<a name="entry-api-uo-getalive-parametri"></a>
### Parametri

- `value` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="entry-api-uo-getalive-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - il positivo serial esiste e non è contrassegnato come morto. Il famoso elemento fornisce anche 1: questo non è il filtro mobile. Un oggetto morto/mancante dà 0.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-getalive-comportamento"></a>
### Comportamento

- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="entry-api-uo-getalive-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getalive-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetAlive();
UO.Print("GetAlive: " + Convert.ToString(result));
```

<a name="entry-api-uo-getalive-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo salva il risultato una volta; true e false definiscono due rami. Print visualizza solo un messaggio di esempio.

```csharp
var active = UO.GetAlive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getalive-2-oggetto-selezionato-e-funzione-completa-readstate---funzione-script"></a>
#### 2. Oggetto selezionato e funzione completa ReadState - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget – oggetto precedentemente selezionato. Exists ne verifica la presenza. obj è l'unico parametro ReadState; la funzione restituisce il risultato del comando senza modifiche. La sua definizione è inclusa nel codice copiato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getalive-3-notare-un-cambiamento-in-mezzo-secondo-classe-di-script"></a>
#### 3. Notare un cambiamento in mezzo secondo: classe di script

**Parametri e flusso di esecuzione:**

- Due chiamate senza argomenti leggono self, UO.Wait(500) imposta 500 millisecondi. Vengono confrontate due immagini; le transizioni intermedie possono essere saltate. Non esiste un'attesa infinita.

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
        var before = UO.GetAlive();
        await Delay(500);
        var after = UO.GetAlive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getalive-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getalive-uogetalive--uogetalive"></a>
#### `UO.GetAlive()` — `UO.GetAlive()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`](IT-Runtime-Helpers-F#helper-f89966cadf85464b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](IT-Runtime-Helpers-8#helper-8da1f65e2c8e3fd4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](IT-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](IT-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getalive-uogetalivevalue--uogetaliveany"></a>
#### `UO.GetAlive(value)` — `UO.GetAlive(Any)`

**Parametri:** `value` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`](IT-Runtime-Helpers-F#helper-f89966cadf85464b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](IT-Runtime-Helpers-5#helper-5c52139ed5d02e16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](IT-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](IT-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->



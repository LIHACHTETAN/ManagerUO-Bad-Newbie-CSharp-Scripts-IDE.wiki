[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Diagnostica e introspezione

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ispezione di oggetti, piastrelle e gump, controllo di nomi, parametri e firme API. La presenza di una firma non conferma la possibilità di un'azione di gioco nello stato attuale.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Help | [UO.Help](IT-UO-Topic-diagnostics-introspection#uo-help) |
| Dump | [UO.Dump](IT-UO-Topic-diagnostics-introspection#uo-dump) |
| Info | [UO.Info](IT-UO-Topic-diagnostics-introspection#uo-info) |
| InfoTile | [UO.InfoTile](IT-UO-Topic-diagnostics-introspection#uo-infotile) |
| InfoGump | [UO.InfoGump](IT-UO-Topic-diagnostics-introspection#uo-infogump) |
| API Name Exists | [UO.ApiNameExists](IT-UO-Topic-diagnostics-introspection#uo-apinameexists) |
| API Signature Exists | [UO.ApiSignatureExists](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) |
| API Parameter Exists | [UO.ApiParameterExists](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) |
| Version | [UO.Version](IT-UO-Topic-diagnostics-introspection#uo-version) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Ispezione

[UO.Help](IT-UO-Topic-diagnostics-introspection#uo-help) · [UO.Dump](IT-UO-Topic-diagnostics-introspection#uo-dump) · [UO.Info](IT-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](IT-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.GetInfo](IT-UO-Topic-diagnostics-introspection#uo-getinfo) · [UO.ExtendedInfo](IT-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [UO.InfoTile](IT-UO-Topic-diagnostics-introspection#uo-infotile) · [UO.InfoGump](IT-UO-Topic-diagnostics-introspection#uo-infogump) · [UO.InfoGumps](IT-UO-Topic-diagnostics-introspection#uo-infogumps) · [UO.ApiNameExists](IT-UO-Topic-diagnostics-introspection#uo-apinameexists) · [UO.ApiParameterExists](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [UO.ApiSignatureExists](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [UO.Version](IT-UO-Topic-diagnostics-introspection#uo-version) · [UO.ClientInfo](IT-UO-Topic-diagnostics-introspection#uo-clientinfo)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.InfoGump

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-diagnostics-introspection#uo-infogump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-diagnostics-introspection#uo-apinameexists)

```csharp
return UO.ApiNameExists("UO.GetType");
```

## Riferimento completo dei comandi

---

<a name="uo-apinameexists"></a>
## UO.ApiNameExists

[Українська](UO-Topic-diagnostics-introspection#uo-apinameexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apinameexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apinameexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apinameexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apinameexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apinameexists)

<a name="uo-apinameexists-firme-c"></a>
### Firme C#

```csharp
int UO.ApiNameExists(object? arg0);
```

Controlla la registrazione del nome della funzione nativa richiamata.

<a name="uo-apinameexists-parametri"></a>
### Parametri

- `name` - Obbligatorio string: Il nome esatto registrato, non l'espressione chiamante. Gli spazi tra maiuscole e bordi non sono importanti; UO. non viene aggiunto automaticamente. Un nome vuoto o sconosciuto dà 0. Le procedure utente non vengono prese in considerazione.

<a name="uo-apinameexists-valore-restituito"></a>
### Valore restituito

`int`: `1` indica che il nome è registrato, `0` che non lo è. In C# usa `result != 0` o `result == 0`. Confrontare `int` con `true` o `false` non è valido. La registrazione non conferma un’azione del server.

<a name="uo-apinameexists-comportamento"></a>
### Comportamento

<a name="uo-apinameexists-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-apinameexists-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="uo-apinameexists-1-uoapinameexists---1---sceneggiatura-diretta"></a>
#### 1. UO.ApiNameExists - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo esempio testa il nome del gioco con un UO esplicito. e restituisce 1. Il nome esatto da testare e il numero di argomenti quando è richiesto sono visibili nella chiamata.

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="uo-apinameexists-2-uoapinameexists--2--funzione-di-script"></a>
#### 2. UO.ApiNameExists — 2 — funzione di script

Si verifica solo la registrazione dei nomi nativi. `Convert.ToInt32` è un metodo .NET, non una voce dell’API UO, quindi `ApiNameExists` restituisce `0`. Il metodo resta disponibile nel normale C#.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="uo-apinameexists-3-uoapinameexists---3---classe-dello-scenario"></a>
#### 3. UO.ApiNameExists - 3 - classe dello scenario

Ogni risultato numerico viene confrontato con `0`; poi `&&` combina due valori `bool`. Per questi nomi il risultato è `false`.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

---

<a name="uo-apiparameterexists"></a>
## UO.ApiParameterExists

[Українська](UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

<a name="uo-apiparameterexists-firme-c"></a>
### Firme C#

```csharp
int UO.ApiParameterExists(object? arg0);
```

Controlla se è registrato un valore di runtime o un oggetto denominato.

<a name="uo-apiparameterexists-parametri"></a>
### Parametri

- `name` - Obbligatorio string: Il nome esatto registrato, non l'espressione chiamante. Gli spazi tra maiuscole e bordi non sono importanti; UO. non viene aggiunto automaticamente. Un nome vuoto o sconosciuto dà 0. Le procedure utente non vengono prese in considerazione.

<a name="uo-apiparameterexists-valore-restituito"></a>
### Valore restituito

`int`: `1` indica che il nome è registrato, `0` che non lo è. In C# usa `result != 0` o `result == 0`. Confrontare `int` con `true` o `false` non è valido. La registrazione non conferma un’azione del server.

<a name="uo-apiparameterexists-comportamento"></a>
### Comportamento

<a name="uo-apiparameterexists-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-apiparameterexists-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="uo-apiparameterexists-1-uoapiparameterexists---1---sceneggiatura-diretta"></a>
#### 1. UO.ApiParameterExists - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo esempio testa il nome del gioco con un UO esplicito. e restituisce 1. Il nome esatto da testare e il numero di argomenti quando è richiesto sono visibili nella chiamata.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="uo-apiparameterexists-2-uoapiparameterexists--2--funzione-di-script"></a>
#### 2. UO.ApiParameterExists — 2 — funzione di script

Viene verificato il selettore registrato `backpack`, che restituisce `1`. Non vengono verificati i parametri dei metodi C# né l’esistenza di uno zaino nel mondo di gioco.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="uo-apiparameterexists-3-uoapiparameterexists---3---classe-dello-scenario"></a>
#### 3. UO.ApiParameterExists - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Il terzo esempio contiene una funzione di supporto completa. Confronta la forma breve rimossa o l'arità non supportata con la forma disponibile. I parametri nome, primo, secondo e conteggio passano i nomi/conteggi invariati. Il risultato è 0 per i controlli di chiamata e 0:1 per i controlli di valore.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

---

<a name="uo-apisignatureexists"></a>
## UO.ApiSignatureExists

[Українська](UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

<a name="uo-apisignatureexists-firme-c"></a>
### Firme C#

```csharp
int UO.ApiSignatureExists(object? arg0, object? arg1);
```

Verifica la registrazione di un nome con il numero di argomenti specificato.

<a name="uo-apisignatureexists-parametri"></a>
### Parametri

- `name` - Obbligatorio string: Il nome esatto registrato, non l'espressione chiamante. Gli spazi tra maiuscole e bordi non sono importanti; UO. non viene aggiunto automaticamente. Un nome vuoto o sconosciuto dà 0. Le procedure utente non vengono prese in considerazione.
- `argumentCount` — Obbligatorio int: il numero completo di argomenti posizionali, inclusi quelli opzionali passati esplicitamente. Una quantità negativa o non supportata dà 0. I tipi degli argomenti stessi non vengono controllati.

<a name="uo-apisignatureexists-valore-restituito"></a>
### Valore restituito

`int`: `1` indica che il nome è registrato, `0` che non lo è. In C# usa `result != 0` o `result == 0`. Confrontare `int` con `true` o `false` non è valido. La registrazione non conferma un’azione del server.

<a name="uo-apisignatureexists-comportamento"></a>
### Comportamento

<a name="uo-apisignatureexists-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-apisignatureexists-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="uo-apisignatureexists-1-uoapisignatureexists---1---sceneggiatura-diretta"></a>
#### 1. UO.ApiSignatureExists - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo esempio testa il nome del gioco con un UO esplicito. e restituisce 1. Il nome esatto da testare e il numero di argomenti quando è richiesto sono visibili nella chiamata.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="uo-apisignatureexists-2-uoapisignatureexists--2--funzione-di-script"></a>
#### 2. UO.ApiSignatureExists — 2 — funzione di script

Vengono verificate le forme di `UO.FindType` con uno e zero argomenti. Il risultato è la stringa `"1:0"`; la forma senza argomenti non è registrata.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="uo-apisignatureexists-3-uoapisignatureexists---3---classe-dello-scenario"></a>
#### 3. UO.ApiSignatureExists - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Il terzo esempio contiene una funzione di supporto completa. Confronta la forma breve rimossa o l'arità non supportata con la forma disponibile. I parametri nome, primo, secondo e conteggio passano i nomi/conteggi invariati. Il risultato è 0 per i controlli di chiamata e 0:1 per i controlli di valore.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

---

<a name="uo-clientinfo"></a>
## UO.ClientInfo

[Українська](UO-Topic-diagnostics-introspection#uo-clientinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-clientinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-clientinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-clientinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-clientinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-clientinfo)

<a name="uo-clientinfo-firme-c"></a>
### Firme C#

```csharp
dynamic UO.ClientInfo();
```

Legge brevi informazioni sul client in esecuzione.

<a name="uo-clientinfo-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-clientinfo-valore-restituito"></a>
### Valore restituito

Matrice di tre string: [0] - nome del prodotto, [1] - versione del client in esecuzione, [2] - directory del client. Gli indici iniziano con 0. Questa non è la stringa JSON, né è un dizionario.

<a name="uo-clientinfo-comportamento"></a>
### Comportamento

- I dati vengono letti da RuntimeProductName, RuntimeProductVersion e ClientPath. Il comando non cambia nulla e non invia nulla al server.
- Utilizzare ArrayLength prima dell'indicizzazione in una funzione di supporto generale. Non confondere le informazioni sul client con le statistiche dei personaggi o la versione del server.
- Legge le informazioni sull'attuale client ClassicUO.

<a name="uo-clientinfo-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-clientinfo-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clientinfo-1-leggi-tutti-e-tre-i-campi-script-diretto"></a>
#### 1. Leggi tutti e tre i campi: script diretto

**Parametri e flusso di esecuzione:**

- 0 - prodotto, 1 - versione, 2 - catalogo. Il valore della versione viene preso all'avvio; nell'esempio non è risolto.

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="uo-clientinfo-2-passa-attraverso-larray---funzione-dello-script"></a>
#### 2. Passa attraverso l'array - funzione dello script

**Parametri e flusso di esecuzione:**

- ArrayLength restituisce il numero di campi. L'ultimo indice valido è uguale alla lunghezza meno 1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientinfo-3-funzione-completa-di-recupero-della-firma-del-client---classe-di-script"></a>
#### 3. Funzione completa di recupero della firma del client - Classe di script

**Parametri e flusso di esecuzione:**

- ClientCaption restituisce una stringa di titolo e versione. L'array originale non viene modificato.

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dump"></a>
## UO.Dump

[Українська](UO-Topic-diagnostics-introspection#uo-dump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-dump) · [English](EN-UO-Topic-diagnostics-introspection#uo-dump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-dump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-dump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-dump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-dump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-dump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-dump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-dump)

<a name="uo-dump-firme-c"></a>
### Firme C#

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

Stampa un'istantanea diagnostica di un oggetto noto al client.

<a name="uo-dump-parametri"></a>
### Parametri

- `object` - Opzionale serial/link. Senza argomenti, viene utilizzato bridge.LastTarget.

<a name="uo-dump-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-dump-comportamento"></a>
### Comportamento

- Il messaggio contiene serial come 0xXXXXXXX, nome, graphic/type, hue e X/Y/Z. I campi vengono letti dal modello locale; un oggetto mancante fornisce un nome vuoto e campi nulli. Il comando non richiede le proprietà del server più recenti.

<a name="uo-dump-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-dump-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="uo-dump-1-istantanea-dellultimo-obiettivo-script-diretto"></a>
#### 1. Istantanea dell'ultimo obiettivo: script diretto

**Parametri e flusso di esecuzione:**

- Un argomento mancante significa LastTarget.

```csharp
UO.Dump();
```

<a name="uo-dump-2-autoscatto-funzione-script"></a>
#### 2. Autoscatto: funzione script

**Parametri e flusso di esecuzione:**

- Tutti i campi sono specifici per il tuo personaggio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Dump("self");
    return null;
}
```

<a name="uo-dump-3-istantanea-delloggetto-ispezionato---classe-script"></a>
#### 3. Istantanea dell'oggetto ispezionato - Classe script

**Parametri e flusso di esecuzione:**

- Il test Exists separa un modello mancante da un oggetto con zero campi.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-extendedinfo"></a>
## UO.ExtendedInfo

[Українська](UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-extendedinfo)

<a name="uo-extendedinfo-firme-c"></a>
### Firme C#

```csharp
dynamic UO.ExtendedInfo();
```

Restituisce quattro campi della configurazione della connessione client corrente.

<a name="uo-extendedinfo-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-extendedinfo-valore-restituito"></a>
### Valore restituito

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="uo-extendedinfo-comportamento"></a>
### Comportamento

- L'ordine dei campi è fisso. ClientPath e CurrentProfilePath sono percorsi client. GameServerAddress e GameServerPort leggono le impostazioni globali. GlobalSettings.IP/Porta: questo è l'indirizzo configurato, senza controllare l'effettiva sessione del peer manager. L'elenco non contiene una password e non richiede informazioni al server. Sono possibili valori vuoti prima di selezionare un profilo/connessione.

<a name="uo-extendedinfo-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-extendedinfo-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extendedinfo-1-campi-di-output-script-diretto"></a>
#### 1. Campi di output: script diretto

**Parametri e flusso di esecuzione:**

- L'array contiene tipi misti, quindi viene utilizzato Convert.ToString.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-extendedinfo-2-stampa-indirizzo-e-porta---funzione-script"></a>
#### 2. Stampa indirizzo e porta - funzione script

**Parametri e flusso di esecuzione:**

- Gli indici 2 e 3 sono l'indirizzo e la porta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="uo-extendedinfo-3-leggi-percorso-profilo---classe-script"></a>
#### 3. Leggi percorso profilo - Classe script

**Parametri e flusso di esecuzione:**

- Indice 1 — CurrentProfilePath, non ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

---

<a name="uo-getinfo"></a>
## UO.GetInfo

[Українська](UO-Topic-diagnostics-introspection#uo-getinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-getinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-getinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-getinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-getinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-getinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-getinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-getinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-getinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-getinfo)

<a name="uo-getinfo-firme-c"></a>
### Firme C#

```csharp
string UO.GetInfo(object? arg0);
```

Restituisce il nome del carattere solo per il selettore di caratteri esatto.

<a name="uo-getinfo-parametri"></a>
### Parametri

- `arg` - string. Il valore esatto del carattere con distinzione tra maiuscole e minuscole chiama GetName("self"); qualsiasi altro valore non è riconosciuto.

<a name="uo-getinfo-valore-restituito"></a>
### Valore restituito

string — nome del tuo personaggio per personaggio; stringa letterale UNKNOWN per tutti gli altri argomenti. Se non è presente alcun carattere, il nome potrebbe essere vuoto.

<a name="uo-getinfo-comportamento"></a>
### Comportamento

- Il confronto StringComparison.Ordinal fa distinzione tra maiuscole e minuscole. È supportato solo il selettore di caratteri. Il comando non effettua richieste di rete: legge il nome dal modello di carattere locale. La finestra FillInfoWindow è controllata separatamente.

<a name="uo-getinfo-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getinfo-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetInfo("character");
UO.Print("GetInfo: " + Convert.ToString(result));
```

<a name="uo-getinfo-1-nome-del-personaggio-sceneggiatura-diretta"></a>
#### 1. Nome del personaggio: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il carattere esatto letterale legge self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

<a name="uo-getinfo-2-altro-caso-funzione-script"></a>
#### 2. Altro caso: funzione script

**Parametri e flusso di esecuzione:**

- Il carattere non corrisponde e restituisce UNKNOWN.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

<a name="uo-getinfo-3-selettore-sconosciuto---classe-di-script"></a>
#### 3. Selettore sconosciuto - classe di script

**Parametri e flusso di esecuzione:**

- Il profilo non è supportato da questa implementazione.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

---

<a name="uo-help"></a>
## UO.Help

[Українська](UO-Topic-diagnostics-introspection#uo-help) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-help) · [English](EN-UO-Topic-diagnostics-introspection#uo-help) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-help) · [Français](FR-UO-Topic-diagnostics-introspection#uo-help) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-help) · [Español](ES-UO-Topic-diagnostics-introspection#uo-help) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-help) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-help) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-help)

<a name="uo-help-firme-c"></a>
### Firme C#

```csharp
void UO.Help();
```

<a name="uo-help-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-help-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-help-comportamento"></a>
### Comportamento

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

<a name="uo-help-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-help-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Help");
UO.Help();
```

<a name="uo-help-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Mostra il suggerimento locale su C# IDE.

```csharp
UO.Help();
```

<a name="uo-help-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias visualizza una riga su UO.*, il prefisso chat configurato e Opzioni > C# IDE > Manuale tramite SystemMessage. Una richiesta di aiuto non viene inviata al server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Help();
    UO.OpenIDE();
    return null;
}
```

<a name="uo-help-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

---

<a name="uo-info"></a>
## UO.Info

[Українська](UO-Topic-diagnostics-introspection#uo-info) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-info) · [English](EN-UO-Topic-diagnostics-introspection#uo-info) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-info) · [Français](FR-UO-Topic-diagnostics-introspection#uo-info) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-info) · [Español](ES-UO-Topic-diagnostics-introspection#uo-info) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-info) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-info) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-info)

<a name="uo-info-firme-c"></a>
### Firme C#

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

Mostra informazioni sull'oggetto o carattere caricato: serial, graphic/type, colore, coordinate e proprietà dell'oggetto.

<a name="uo-info-parametri"></a>
### Parametri

- `object` — Numero di serie di un oggetto/carattere specifico: numero, stringa esadecimale/decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; controllare Exists prima dell'azione. Nella forma senza argomenti, la procedura normale utilizza lasttarget; Il comando interattivo richiede di selezionare un oggetto con il mouse.

<a name="uo-info-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Il risultato non può essere assegnato come serial, graphic/type, quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

<a name="uo-info-comportamento"></a>
### Comportamento

- Il tipo di oggetto determina campi aggiuntivi: l'articolo ha Contenitore, Livello, Importo; il personaggio ha HP/Mana/Stamina, notorietà e altri stati. Un oggetto inaccessibile fornisce un messaggio, non informazioni su un altro oggetto.
- Info si riferisce agli oggetti; InfoGump/InfoGumps - alle finestre del server, InfoTile - a terra/statico.

<a name="uo-info-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-info-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Info");
UO.Info();
```

<a name="uo-info-1-informazioni-su-di-te-dalla-sceneggiatura-sceneggiatura-diretta"></a>
#### 1. Informazioni su di te dalla sceneggiatura: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- object=self - proprio carattere.
- Il testo viene inviato al giornale. Info non ha una stringa di ritorno.

```csharp
UO.Info("self");
```

<a name="uo-info-2-controllare-oggetto-con-nome---funzione-script"></a>
#### 2. Controllare Oggetto con nome - Funzione script

**Parametri e flusso di esecuzione:**

- il petto deve essere specificato tramite AddObject; Questo è serial del petto.
- Exists impedisce di richiedere informazioni su un oggetto mancante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-info-3-ultimo-target-e-lettura-separata-type---classe-scenario"></a>
#### 3. Ultimo target e lettura separata type - classe scenario

**Parametri e flusso di esecuzione:**

- Info() in questa procedura seleziona lasttarget.
- GetGraphic restituisce separatamente il numerico graphic/type. Info stesso non restituisce nulla.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infocolor"></a>
## UO.InfoColor

[Українська](UO-Topic-diagnostics-introspection#uo-infocolor) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infocolor) · [English](EN-UO-Topic-diagnostics-introspection#uo-infocolor) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infocolor) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infocolor) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infocolor) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infocolor) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infocolor) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infocolor) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infocolor)

<a name="uo-infocolor-firme-c"></a>
### Firme C#

```csharp
void UO.InfoColor();
void UO.InfoColor(object? arg0);
```

Stampa l'oggetto hue noto.

<a name="uo-infocolor-parametri"></a>
### Parametri

- `object` - Opzionale serial/alias. Senza discussione - bridge.LastTarget, non self.

<a name="uo-infocolor-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-infocolor-comportamento"></a>
### Comportamento

- ExecuteLegacyManualAlias legge il bridge.GetColor, formatta 0x da X4 e esce attraverso SystemMessage. Per il valore int utilizzare GetColor; il risultato di questo comando non restituisce hue.
- Il colore locale è leggibile; l'oggetto sconosciuto dà il valore GetColor secondo le regole del bridge (solitamente 0). Un hue nullo di per sé non dimostra l'assenza di un oggetto.

<a name="uo-infocolor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-infocolor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.InfoColor");
UO.InfoColor();
```

<a name="uo-infocolor-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Stampa l'oggetto hue noto.

```csharp
UO.InfoColor();
```

<a name="uo-infocolor-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias legge il bridge.GetColor, formatta 0x da X4 e esce attraverso SystemMessage. Per il valore int utilizzare GetColor; il risultato di questo comando non restituisce hue.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoColor("self");
    return null;
}
```

<a name="uo-infocolor-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il colore locale è leggibile; l'oggetto sconosciuto dà il valore GetColor secondo le regole del bridge (solitamente 0). Un hue nullo di per sé non dimostra l'assenza di un oggetto.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.InfoColor("lasttarget");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infogump"></a>
## UO.InfoGump

[Українська](UO-Topic-diagnostics-introspection#uo-infogump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infogump) · [English](EN-UO-Topic-diagnostics-introspection#uo-infogump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infogump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infogump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infogump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infogump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infogump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infogump)

<a name="uo-infogump-firme-c"></a>
### Firme C#

```csharp
void UO.InfoGump();
void UO.InfoGump(object? arg0);
```

Apre un ispettore testo dettagliato del server gump.

<a name="uo-infogump-parametri"></a>
### Parametri

- `gump` - Selettore finestra opzionale. int o stringa numerica: cerca prima una corrispondenza esatta GumpID/serial, quindi l'indice con 0. -1 è il gump selezionato da questo script e, se non è presente, l'ultimo nell'elenco corrente. Gli altri int negativi mantengono il bit 32 ID. Questo è un selettore, in contrapposizione al rigoroso GumpIndex in NumGump*.

<a name="uo-infogump-valore-restituito"></a>
### Valore restituito

void: non restituisce nulla. Il risultato non può essere interpretato come conferma del server o bool.

<a name="uo-infogump-comportamento"></a>
### Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- L'ispettore mostra serial/GumpID, posizione, dimensioni, pagine, pulsanti e il loro ButtonID, interruttori, campi di input e albero di controllo. Il testo può essere selezionato e copiato.
- InfoGump senza argomenti utilizza la finestra selezionata/ultima. InfoGumps senza argomenti mostra la tabella degli indici e ID di tutte le finestre. L'argomento per entrambi i comandi apre un ispettore dettagliato di una finestra.
- L'apertura dell'ispettore dettagliato rende il gump esaminato selezionato per SendGumpSelect(buttonId). Se non è presente alcuna finestra, viene visualizzato un messaggio; questo non restituisce bool.

<a name="uo-infogump-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-infogump-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.InfoGump");
UO.InfoGump();
```

<a name="uo-infogump-1-apri-ispettore---script-diretto"></a>
#### 1. Apri ispettore - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti: InfoGump mostra la finestra selezionata/ultima, InfoGumps mostra l'elenco delle finestre.

```csharp
UO.InfoGump();
```

<a name="uo-infogump-2-esplora-la-funzione-script-specifica-id"></a>
#### 2. Esplora la funzione script specifica ID

**Parametri e flusso di esecuzione:**

- 0x87654321 è un esempio di ID con il bit più significativo. Viene confrontato esattamente e non sostituito dall'ultima finestra.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGump(0x87654321);
    return null;
}
```

<a name="uo-infogump-3-visualizza-lelenco-quindi-una-specifica-classe-di-script-di-finestra"></a>
#### 3. Visualizza l'elenco, quindi una specifica classe di script di finestra

**Parametri e flusso di esecuzione:**

- La prima chiamata mostra l'elenco. Successivamente viene letto il GumpID della prima finestra e si apre l'ispettore dettagliato; se ID sono uguali verrà selezionata la prima corrispondenza.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infogumps"></a>
## UO.InfoGumps

[Українська](UO-Topic-diagnostics-introspection#uo-infogumps) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infogumps) · [English](EN-UO-Topic-diagnostics-introspection#uo-infogumps) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infogumps) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infogumps) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infogumps) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infogumps) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogumps) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infogumps) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infogumps)

<a name="uo-infogumps-firme-c"></a>
### Firme C#

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

Senza argomenti, apre un elenco di server gump attivi; con un argomento: un ispettore dettagliato del gump selezionato.

<a name="uo-infogumps-parametri"></a>
### Parametri

- `gump` - Selettore finestra opzionale. int o stringa numerica: cerca prima una corrispondenza esatta GumpID/serial, quindi l'indice con 0. -1 è il gump selezionato da questo script e, se non è presente, l'ultimo nell'elenco corrente. Gli altri int negativi mantengono il bit 32 ID. Questo è un selettore, in contrapposizione al rigoroso GumpIndex in NumGump*.

<a name="uo-infogumps-valore-restituito"></a>
### Valore restituito

void: non restituisce nulla. Il risultato non può essere interpretato come conferma del server o bool.

<a name="uo-infogumps-comportamento"></a>
### Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- L'ispettore mostra serial/GumpID, posizione, dimensioni, pagine, pulsanti e il loro ButtonID, interruttori, campi di input e albero di controllo. Il testo può essere selezionato e copiato.
- InfoGump senza argomenti utilizza la finestra selezionata/ultima. InfoGumps senza argomenti mostra la tabella degli indici e ID di tutte le finestre. L'argomento per entrambi i comandi apre un ispettore dettagliato di una finestra.
- L'apertura dell'ispettore dettagliato rende il gump esaminato selezionato per SendGumpSelect(buttonId). Se non è presente alcuna finestra, viene visualizzato un messaggio; questo non restituisce bool.

<a name="uo-infogumps-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-infogumps-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.InfoGumps");
UO.InfoGumps();
```

<a name="uo-infogumps-1-apri-ispettore---script-diretto"></a>
#### 1. Apri ispettore - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti: InfoGump mostra la finestra selezionata/ultima, InfoGumps mostra l'elenco delle finestre.

```csharp
UO.InfoGumps();
```

<a name="uo-infogumps-2-esplora-la-funzione-script-specifica-id"></a>
#### 2. Esplora la funzione script specifica ID

**Parametri e flusso di esecuzione:**

- 0x87654321 è un esempio di ID con il bit più significativo. Viene confrontato esattamente e non sostituito dall'ultima finestra.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

<a name="uo-infogumps-3-visualizza-lelenco-quindi-una-specifica-classe-di-script-di-finestra"></a>
#### 3. Visualizza l'elenco, quindi una specifica classe di script di finestra

**Parametri e flusso di esecuzione:**

- La prima chiamata mostra l'elenco. Successivamente viene letto il GumpID della prima finestra e si apre l'ispettore dettagliato; se ID sono uguali verrà selezionata la prima corrispondenza.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infotile"></a>
## UO.InfoTile

[Українська](UO-Topic-diagnostics-introspection#uo-infotile) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infotile) · [English](EN-UO-Topic-diagnostics-introspection#uo-infotile) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infotile) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infotile) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infotile) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infotile) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infotile) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infotile) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infotile)

<a name="uo-infotile-firme-c"></a>
### Firme C#

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Mostra informazioni sull'oggetto terrestre/statico della mappa corrente.

<a name="uo-infotile-parametri"></a>
### Parametri

- `x` — Coordinata mondiale X. Nella forma con un argomento, Y è presa dal carattere.
- `y` — Coordinata mondiale Y. Due argomenti specificano X/Y; Questo comando non ha parametri Z o mappa.

<a name="uo-infotile-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Il risultato non può essere assegnato come serial, graphic/type, quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

<a name="uo-infotile-comportamento"></a>
### Comportamento

- Un comando interattivo senza argomenti apre l'ambito per ground/static; La scelta dell'oggetto o del personaggio viene rifiutata. Il riquadro selezionato viene visualizzato nella finestra e nel diario.
- Uno script normale senza argomenti legge X/Y del carattere senza ambito. Le forme delle coordinate cercano specificamente il Land della cella specificata: non selezionano un livello Z statico.
- Nella modalità di comando, nella finestra viene mostrato anche il terreno trovato. In uno script normale, le informazioni vengono inviate al registro. Per leggere i record statici in un array, utilizzare GetStaticTileData/GetWorldCell.
- La mappa deve essere caricata. Se non c'è terreno, non verrà restituito alcun oggetto: verrà visualizzato un messaggio.

<a name="uo-infotile-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-infotile-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.InfoTile");
UO.InfoTile();
```

<a name="uo-infotile-1-il-terreno-sotto-il-personaggio-è-una-sceneggiatura-diretta"></a>
#### 1. Il terreno sotto il personaggio è una sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti; nella procedura X/Y viene preso dal carattere.
- Questo è un output di informazioni, non un numero di array o di livello.

```csharp
UO.InfoTile();
```

<a name="uo-infotile-2-una-determinata-cella-è-una-funzione-di-script"></a>
#### 2. Una determinata cella è una funzione di script

**Parametri e flusso di esecuzione:**

- x=1445, y=1690 — cella della carta corrente.
- Il comando descrive il terreno di questa cella; per un oggetto statico è necessaria una selezione interattiva o API leggi statico.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

<a name="uo-infotile-3-cella-vicina-lungo-x---classe-dello-scenario"></a>
#### 3. Cella vicina lungo X - classe dello scenario

**Parametri e flusso di esecuzione:**

- Viene trasmesso solo x; Y rimane la coordinata del personaggio.
- Altezza e mappa non sono specificate come argomenti.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```

---

<a name="uo-version"></a>
## UO.Version

[Українська](UO-Topic-diagnostics-introspection#uo-version) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-version) · [English](EN-UO-Topic-diagnostics-introspection#uo-version) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-version) · [Français](FR-UO-Topic-diagnostics-introspection#uo-version) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-version) · [Español](ES-UO-Topic-diagnostics-introspection#uo-version) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-version) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-version) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-version)

<a name="uo-version-firme-c"></a>
### Firme C#

```csharp
void UO.Version();
```

Stampa il nome e la versione runtime del prodotto.

<a name="uo-version-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-version-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-version-comportamento"></a>
### Comportamento

- ExecuteLegacyManualAlias uscite bridge.RuntimeProductName e bridge.RuntimeProductVersion tramite SystemMessage. Questa è una stringa di registro, non il numero di versione restituito.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

<a name="uo-version-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-version-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Version");
UO.Version();
```

<a name="uo-version-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Stampa il nome e la versione runtime del prodotto.

```csharp
UO.Version();
```

<a name="uo-version-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias uscite bridge.RuntimeProductName e bridge.RuntimeProductVersion tramite SystemMessage. Questa è una stringa di registro, non il numero di versione restituito.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Version();
    UO.Help();
    return null;
}
```

<a name="uo-version-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```

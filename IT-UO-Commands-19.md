# Comandi UO 19

<a name="entry-api-uo-maxhp"></a>

[Українська](UO-Commands-23#entry-api-uo-maxhp) · [Русский](RU-UO-Commands-23#entry-api-uo-maxhp) · [English](EN-UO-Commands-18#entry-api-uo-maxhp) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxhp) · [Français](FR-UO-Commands-19#entry-api-uo-maxhp) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxhp) · [Español](ES-UO-Commands-19#entry-api-uo-maxhp) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxhp) · [日本語](JA-UO-Commands-20#entry-api-uo-maxhp) · [한국어](KO-UO-Commands-19#entry-api-uo-maxhp)

<a name="entry-api-uo-maxhp-uomaxhp"></a>
## UO.MaxHP

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-maxhp-firme-c"></a>
### Firme C

```csharp
int UO.MaxHP();
```

Legge l'integrità massima dal modello locale.

<a name="entry-api-uo-maxhp-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-maxhp-valore-restituito"></a>
### Valore restituito

int è il valore del campo HitsMax, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="entry-api-uo-maxhp-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="entry-api-uo-maxhp-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-maxhp-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(result));
```

<a name="entry-api-uo-maxhp-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxhp-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.MaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-maxhp-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxHP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxhp-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-maxhp-uomaxhp--uomaxhp"></a>
#### `UO.MaxHP()` — `UO.MaxHP()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxHP]`](IT-Runtime-Helpers-C#helper-c58ba8b32c9a0765).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](IT-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxlife"></a>

[Українська](UO-Commands-23#entry-api-uo-maxlife) · [Русский](RU-UO-Commands-23#entry-api-uo-maxlife) · [English](EN-UO-Commands-18#entry-api-uo-maxlife) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxlife) · [Français](FR-UO-Commands-19#entry-api-uo-maxlife) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxlife) · [Español](ES-UO-Commands-19#entry-api-uo-maxlife) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxlife) · [日本語](JA-UO-Commands-20#entry-api-uo-maxlife) · [한국어](KO-UO-Commands-19#entry-api-uo-maxlife)

<a name="entry-api-uo-maxlife-uomaxlife"></a>
## UO.MaxLife

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-maxlife-firme-c"></a>
### Firme C

```csharp
dynamic UO.MaxLife();
```

Legge l'integrità massima dal modello locale.

<a name="entry-api-uo-maxlife-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-maxlife-valore-restituito"></a>
### Valore restituito

int è il valore del campo HitsMax, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="entry-api-uo-maxlife-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="entry-api-uo-maxlife-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-maxlife-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.MaxLife();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-maxlife-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.MaxLife();
UO.Print("MaxLife: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxlife-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.MaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-maxlife-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxlife-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-maxlife-uomaxlife--uomaxlife"></a>
#### `UO.MaxLife()` — `UO.MaxLife()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-e2e61172cd859014).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](IT-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "maxlife": return new InjectionValue(bridge.GetMaxHP(bridge.Self));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxmana"></a>

[Українська](UO-Commands-23#entry-api-uo-maxmana) · [Русский](RU-UO-Commands-23#entry-api-uo-maxmana) · [English](EN-UO-Commands-18#entry-api-uo-maxmana) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxmana) · [Français](FR-UO-Commands-19#entry-api-uo-maxmana) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxmana) · [Español](ES-UO-Commands-19#entry-api-uo-maxmana) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxmana) · [日本語](JA-UO-Commands-21#entry-api-uo-maxmana) · [한국어](KO-UO-Commands-19#entry-api-uo-maxmana)

<a name="entry-api-uo-maxmana-uomaxmana"></a>
## UO.MaxMana

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-maxmana-firme-c"></a>
### Firme C

```csharp
dynamic UO.MaxMana();
```

Legge il mana massimo dal modello locale.

<a name="entry-api-uo-maxmana-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-maxmana-valore-restituito"></a>
### Valore restituito

int è il valore del campo ManaMax, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="entry-api-uo-maxmana-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="entry-api-uo-maxmana-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-maxmana-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.MaxMana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-maxmana-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.MaxMana();
UO.Print("MaxMana: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxmana-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.MaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-maxmana-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxMana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxmana-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-maxmana-uomaxmana--uomaxmana"></a>
#### `UO.MaxMana()` — `UO.MaxMana()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-3#helper-30302ce04e3fb103).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](IT-Runtime-Helpers-7#helper-761d2d1a6c5d63f8): `bridge.MaxMana`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "maxmana": return new InjectionValue(bridge.MaxMana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxstam"></a>

[Українська](UO-Commands-23#entry-api-uo-maxstam) · [Русский](RU-UO-Commands-23#entry-api-uo-maxstam) · [English](EN-UO-Commands-18#entry-api-uo-maxstam) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxstam) · [Français](FR-UO-Commands-19#entry-api-uo-maxstam) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxstam) · [Español](ES-UO-Commands-19#entry-api-uo-maxstam) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxstam) · [日本語](JA-UO-Commands-21#entry-api-uo-maxstam) · [한국어](KO-UO-Commands-19#entry-api-uo-maxstam)

<a name="entry-api-uo-maxstam-uomaxstam"></a>
## UO.MaxStam

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-maxstam-firme-c"></a>
### Firme C

```csharp
dynamic UO.MaxStam();
```

Legge la resistenza massima dal modello locale.

<a name="entry-api-uo-maxstam-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-maxstam-valore-restituito"></a>
### Valore restituito

int è il valore del campo StaminaMax, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="entry-api-uo-maxstam-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="entry-api-uo-maxstam-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-maxstam-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.MaxStam();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-maxstam-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.MaxStam();
UO.Print("MaxStam: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxstam-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.MaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-maxstam-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxStam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxstam-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-maxstam-uomaxstam--uomaxstam"></a>
#### `UO.MaxStam()` — `UO.MaxStam()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-2#helper-2772f611bcafdf79).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](IT-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "maxstam": return new InjectionValue(bridge.MaxStamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxstamina"></a>

[Українська](UO-Commands-23#entry-api-uo-maxstamina) · [Русский](RU-UO-Commands-23#entry-api-uo-maxstamina) · [English](EN-UO-Commands-18#entry-api-uo-maxstamina) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxstamina) · [Français](FR-UO-Commands-19#entry-api-uo-maxstamina) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxstamina) · [Español](ES-UO-Commands-19#entry-api-uo-maxstamina) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxstamina) · [日本語](JA-UO-Commands-21#entry-api-uo-maxstamina) · [한국어](KO-UO-Commands-19#entry-api-uo-maxstamina)

<a name="entry-api-uo-maxstamina-uomaxstamina"></a>
## UO.MaxStamina

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-maxstamina-firme-c"></a>
### Firme C

```csharp
int UO.MaxStamina();
```

Legge la resistenza massima dal modello locale.

<a name="entry-api-uo-maxstamina-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-maxstamina-valore-restituito"></a>
### Valore restituito

int è il valore del campo StaminaMax, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="entry-api-uo-maxstamina-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="entry-api-uo-maxstamina-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-maxstamina-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-maxstamina-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxstamina-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.MaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-maxstamina-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxstamina-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-maxstamina-uomaxstamina--uomaxstamina"></a>
#### `UO.MaxStamina()` — `UO.MaxStamina()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxStamina]`](IT-Runtime-Helpers-0#helper-0655e39bb02ac95f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](IT-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxweight"></a>

[Українська](UO-Commands-23#entry-api-uo-maxweight) · [Русский](RU-UO-Commands-23#entry-api-uo-maxweight) · [English](EN-UO-Commands-18#entry-api-uo-maxweight) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxweight) · [Français](FR-UO-Commands-19#entry-api-uo-maxweight) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxweight) · [Español](ES-UO-Commands-19#entry-api-uo-maxweight) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxweight) · [日本語](JA-UO-Commands-21#entry-api-uo-maxweight) · [한국어](KO-UO-Commands-19#entry-api-uo-maxweight)

<a name="entry-api-uo-maxweight-uomaxweight"></a>
## UO.MaxWeight

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-maxweight-firme-c"></a>
### Firme C

```csharp
int UO.MaxWeight();
```

Legge il contatore dello stato del tuo personaggio: peso massimo in pietre.

<a name="entry-api-uo-maxweight-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-maxweight-valore-restituito"></a>
### Valore restituito

int — peso massimo in pietre, 0..65535 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="entry-api-uo-maxweight-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.WeightMax se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- MaxWeight legge la cache WeightMax. Lo stato nativo type >= 5 imposta il limite del server su UInt16, anche se è uguale a 0. Il vecchio stato esteso lo calcola una volta alla ricezione: protocollo UO >= 5.0.0a - 7 * floor(Strength / 2) + 40; quello più vecchio è Strength * 4 + 25. Il risultato viene salvato come UInt16; i valori estremi vengono avvolti modulo 65536. Converti.ToString=101 dà rispettivamente 390 o 429. Quando si modifica Strength separatamente, il getter stesso non ricalcola il limite.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="entry-api-uo-maxweight-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-maxweight-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.MaxWeight();
UO.Print("MaxWeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-maxweight-1-visualizza-contatore-salvato---script-diretto"></a>
#### 1. Visualizza contatore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza una chiamata senza argomento al proprio carattere; Convert.ToString formatta il numero del log senza cambiarne il significato.

```csharp
var value = UO.MaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxweight-2-osserva-il-cambiamento---funzione-script"></a>
#### 2. Osserva il cambiamento - Funzione script

**Parametri e flusso di esecuzione:**

- UO.Wait(500) separa il prima e il dopo di 500 millisecondi. difference can be positive, zero or negative; Gli aggiornamenti temporanei e le modifiche ai personaggi potrebbero essere saltati. La pausa è un esempio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.MaxWeight();
    await Delay(500);
    var after = UO.MaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-maxweight-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- CanCarry(extra) ottiene un peso extra in pietre; 10 è un esempio, non il numero di stack. Rifiuta extra negativo, nessun giocatore o massimo <= 0, legge il peso e il limite attuali, quindi restituisce bool: true o false con extra <= massimo - corrente. La sottrazione evita l'eccesso di corrente + extra. In caso di sovraccarico, il risultato è false anche per extra=0. Questa è una valutazione locale, non una risoluzione del server; le letture non sono atomiche e il peso zero potrebbe essere sconosciuto.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxweight-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-maxweight-uomaxweight--uomaxweight"></a>
#### `UO.MaxWeight()` — `UO.MaxWeight()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MaxWeight`](IT-Runtime-Helpers-7#helper-700ab046583b1c4f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](IT-Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MaxWeight() => bridge.MaxWeight;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-menuhookpresent"></a>

[Українська](UO-Commands-23#entry-api-uo-menuhookpresent) · [Русский](RU-UO-Commands-23#entry-api-uo-menuhookpresent) · [English](EN-UO-Commands-18#entry-api-uo-menuhookpresent) · [Deutsch](DE-UO-Commands-19#entry-api-uo-menuhookpresent) · [Français](FR-UO-Commands-19#entry-api-uo-menuhookpresent) · [Italiano](IT-UO-Commands-19#entry-api-uo-menuhookpresent) · [Español](ES-UO-Commands-19#entry-api-uo-menuhookpresent) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-menuhookpresent) · [日本語](JA-UO-Commands-21#entry-api-uo-menuhookpresent) · [한국어](KO-UO-Commands-19#entry-api-uo-menuhookpresent)

<a name="entry-api-uo-menuhookpresent-uomenuhookpresent"></a>
## UO.MenuHookPresent

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-menuhookpresent-firme-c"></a>
### Firme C

```csharp
dynamic UO.MenuHookPresent();
```

`UO.MenuHookPresent()` rimuove le registrazioni scadute e restituisce `1` se nel client esiste una regola attiva di qualsiasi proprietario, altrimenti `0`.

<a name="entry-api-uo-menuhookpresent-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-menuhookpresent-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - _manager.HasMenuHooks, 0 - nessun hook. Il menu stesso potrebbe ancora mancare.

<a name="entry-api-uo-menuhookpresent-comportamento"></a>
### Comportamento

- `UO.MenuHookPresent()` rimuove le registrazioni scadute e restituisce `1` se nel client esiste una regola attiva di qualsiasi proprietario, altrimenti `0`.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-menuhookpresent-durata-delle-risposte-automatiche"></a>
### Durata delle risposte automatiche

Una regola creata da uno script appartiene alla sua esecuzione e all’invocazione corrente della procedura denominata in background. Stop, la conclusione normale o un’eccezione non gestita del proprietario fanno scadere automaticamente le sue regole.

`UO.WaitMenu` consuma ogni regola dopo una selezione riuscita. `UO.AutoMenu` e `UO.VendorMenu` con due argomenti possono rispondere ripetutamente solo mentre il proprietario è attivo. «Persistente» significa ripetibile entro questa durata.

Arrestare una procedura in background conserva le regole della procedura principale, degli altri script e le impostazioni manuali della console. `UO.CancelMenu()` continua a cancellare esplicitamente tutte le risposte automatiche del client; non aggiungerlo a `finally` per ripulire il proprietario.

`UO.MenuHookPresent()` rimuove le registrazioni scadute e restituisce `1` se nel client esiste una regola attiva di qualsiasi proprietario, altrimenti `0`.

Negli esempi con registrazione, `UO.Wait(10000)` mantiene attivo il proprietario durante un’attesa di 10 secondi. Non apre un menu: aprire l’oggetto di gioco adatto durante tale intervallo. Le regole inutilizzate scadono quando termina il proprietario.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-menuhookpresent-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-menuhookpresent-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.MenuHookPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-menuhookpresent-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- `UO.MenuHookPresent()` rimuove le registrazioni scadute e restituisce `1` se nel client esiste una regola attiva di qualsiasi proprietario, altrimenti `0`.

```csharp
UO.Print(UO.MenuHookPresent());
```

<a name="entry-api-uo-menuhookpresent-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- `UO.MenuHookPresent()` rimuove le registrazioni scadute e restituisce `1` se nel client esiste una regola attiva di qualsiasi proprietario, altrimenti `0`. Non attende un menu, non controlla il gump del server e non consuma un hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    // Mantenere attivo il proprietario durante l’attesa del menu.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-menuhookpresent-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-menuhookpresent-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-menuhookpresent-uomenuhookpresent--uomenuhookpresent"></a>
#### `UO.MenuHookPresent()` — `UO.MenuHookPresent()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-0f0f8a149464c280).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](IT-Runtime-Helpers-5#helper-5cac47b67425f76b): `bridge.MenuHookPresent()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-menupresent"></a>

[Українська](UO-Commands-23#entry-api-uo-menupresent) · [Русский](RU-UO-Commands-23#entry-api-uo-menupresent) · [English](EN-UO-Commands-18#entry-api-uo-menupresent) · [Deutsch](DE-UO-Commands-19#entry-api-uo-menupresent) · [Français](FR-UO-Commands-19#entry-api-uo-menupresent) · [Italiano](IT-UO-Commands-19#entry-api-uo-menupresent) · [Español](ES-UO-Commands-19#entry-api-uo-menupresent) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-menupresent) · [日本語](JA-UO-Commands-21#entry-api-uo-menupresent) · [한국어](KO-UO-Commands-19#entry-api-uo-menupresent)

<a name="entry-api-uo-menupresent-uomenupresent"></a>
## UO.MenuPresent

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-menupresent-firme-c"></a>
### Firme C

```csharp
dynamic UO.MenuPresent();
```

MenuPresent chiama direttamente WaitingMenu.

<a name="entry-api-uo-menupresent-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-menupresent-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - c'è un menu del server, 0 - no.

<a name="entry-api-uo-menupresent-comportamento"></a>
### Comportamento

- MenuPresent chiama direttamente WaitingMenu. Non controlla GetGumpsCount, menu contestuali o hook registrati.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

<a name="entry-api-uo-menupresent-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-menupresent-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.MenuPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-menupresent-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- MenuPresent chiama direttamente WaitingMenu.

```csharp
UO.Print(UO.MenuPresent());
```

<a name="entry-api-uo-menupresent-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- MenuPresent chiama direttamente WaitingMenu. Non controlla GetGumpsCount, menu contestuali o hook registrati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-menupresent-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-menupresent-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-menupresent-uomenupresent--uomenupresent"></a>
#### `UO.MenuPresent()` — `UO.MenuPresent()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-D#helper-d6f4fb62dbe5bb03).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](IT-Runtime-Helpers-0#helper-076caedfd3dc2711): `bridge.MenuPresent()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-messenger"></a>

[Українська](UO-Commands-23#entry-api-uo-messenger) · [Русский](RU-UO-Commands-23#entry-api-uo-messenger) · [English](EN-UO-Commands-18#entry-api-uo-messenger) · [Deutsch](DE-UO-Commands-19#entry-api-uo-messenger) · [Français](FR-UO-Commands-19#entry-api-uo-messenger) · [Italiano](IT-UO-Commands-19#entry-api-uo-messenger) · [Español](ES-UO-Commands-19#entry-api-uo-messenger) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-messenger) · [日本語](JA-UO-Commands-21#entry-api-uo-messenger) · [한국어](KO-UO-Commands-20#entry-api-uo-messenger)

<a name="entry-api-uo-messenger-uomessenger"></a>
## UO.Messenger

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-messenger-firme-c"></a>
### Firme C

```csharp
dynamic UO.Messenger(object? provider);
```

Crea un oggetto per le notifiche di testo e la ricezione di messaggi Telegram, Discord o Viber. Ad esempio, lo script potrebbe segnalare la fine della raccolta delle risorse o verificare una richiesta di interruzione da parte di un utente prespecificato. La creazione di un oggetto non connette ancora il bot e non invia nulla.

<a name="entry-api-uo-messenger-parametri"></a>
### Parametri

- `provider` - string: "telegramma", "discord" o "viber"; il caso non è importante Altri valori causano un errore.

<a name="entry-api-uo-messenger-valore-restituito"></a>
### Valore restituito

Oggetto Messenger. Questo non è bool e non ID. ID messaggi, mittenti e chat in questo oggetto sono sempre string: confrontali con stringhe, non convertire tramite Convert.ToInt32/Convert.ToDouble.

<a name="entry-api-uo-messenger-comportamento"></a>
### Comportamento

- `Provider() → string`; `Connected() → 1/0` (true/false): Venditore ed esito dell'ultimo controllo autorizzativo. Connected non garantisce la disponibilità di Internet in questo momento.
- `Connect(token) → null`: controlla il token del bot; `ConnectFromFile(path) → null`: legge il token UTF-8 dal file fino a 1024 byte. Il percorso relativo viene calcolato dalla cartella dello script corrente. La riconnessione richiede Disconnect. Gli errori possono essere rilevati da Try/Catch.
- `Disconnect() → null`: interrompe la ricezione locale, cancella token e cursori; l'oggetto può essere nuovamente collegato. `Dispose() → null`: chiude completamente l'oggetto.
- `SendMessage(text, recipient) → string`: ID messaggio ricevuto. Parametri: chat di testo e stringhe ID Telegram, canale ID Discord o abbonato ID Viber. Limiti di lunghezza: 4096/2000/7000 rispettivamente; anche Viber JSON ≤30000 byte. Il testo vuoto è vietato. Discord non crea menzioni di tutti/ruoli.
- `WatchChannel(channelId) → null`: Discord, ricorda l'ultimo messaggio corrente e legge solo quelli successivi. `WatchChannel(channelId, afterMessageId) → null`: inizia dopo la stringa data ID; "0" include la cronologia. Fino a 32 canali per oggetto.
- `Receive(timeoutSeconds) → Array`; `Receive()`: 0 timeout. Intervallo 0..20 secondi; un array vuoto significa che non ci sono messaggi di testo disponibili. Telegram utilizza il polling long, Discord interroga i canali selezionati, Viber legge la coda del webhook. La richiesta di rete può richiedere fino a 30 secondi.
- Ciascuno MessengerMessage: `Id()`, `SenderId()`, `SenderName()`, `ChatId()`, `Text()` → string. Un post di Telegram da un canale potrebbe non avere SenderId. Gli allegati, gli eventi non testuali e i messaggi Discord dei bot non verranno restituiti.
- `RetryAfter() → int`: quanti secondi attendere dopo aver limitato il servizio. Prima della scadenza di questo periodo, le nuove richieste HTTP non vengono eseguite. L'invio dopo un errore non viene ripetuto automaticamente: il server potrebbe aver già ricevuto il messaggio.
- `StartReceiver(localPort, publicHttpsUrl) → int`: solo Viber; port 1..65535, restituisce la porta locale occupata. L'indirizzo pubblico HTTPS deve terminare con /viber/ e inoltrare POST a 127.0.0.1:port/viber/ con il corpo originale e l'intestazione della firma in anticipo. Il metodo registra un webhook con Viber.
- Hai bisogno di un token bot, non di una password per un account personale. Telegram con un webhook esistente viene rifiutato senza rimuoverlo. Discord richiede permessi di lettura/invio del canale e MESSAGE_CONTENT per il testo accessibile; Viber invia agli utenti iscritti.
- Receive salva il cursore solo dopo aver analizzato l'intero stack. Telegram/Discord restituisce fino a 100 voci per richiesta; richiamare nuovamente la ricezione per i pacchetti successivi. Discord senza il secondo argomento WatchChannel salta la vecchia storia.
- Viber controlla HMAC-SHA256 del corpo di origine. Coda - I messaggi 100, ripetuti ID vengono memorizzati per le ultime consegne 2048; l'overflow dà HTTP 503 per riprovare da parte del servizio. Hai bisogno di un proxy HTTPS con Content-Length; le richieste in blocchi sull'input locale vengono rifiutate.
- Il token non viene registrato nel profilo Connect, nel testo dell'errore o nella cronologia degli argomenti. Utilizzare ConnectFromFile per evitare di memorizzarlo in variabili di script visibili al debugger. Non pubblicare file token.
- Creare un oggetto all'interno di una procedura. Non più di 32 contemporaneamente; Using/Dispose lo libera prima. Quando uno script viene completato, fallisce o si interrompe, tutti i suoi oggetti messenger vengono chiusi. La chiusura del ricevitore Viber non elimina il webhook dal servizio.
- Questa è un'interfaccia testuale: non esegue il testo ricevuto come codice e non collega account di gioco. Le condizioni per fidarsi del mittente sono impostate dallo script stesso.

<a name="entry-api-uo-messenger-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-messenger-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
dynamic messenger = UO.Messenger("telegram");
UO.Print(messenger.Provider());
messenger.Dispose();
```

<a name="entry-api-uo-messenger-1-telegram-notifica-al-termine-dei-lavori---script-diretto"></a>
#### 1. Telegram: notifica al termine dei lavori - script diretto

**Parametri e flusso di esecuzione:**

- Posiziona telegram-token.txt accanto allo script, sostituisci 12345678 con la tua chat ID. L'esempio invia una notifica e restituisce la stringa ID; la ricezione di una risposta dal server non conferma la lettura umana.
- Hai bisogno delle tue impostazioni del bot. Gli esempi vengono testati con risposte ai test locali; non sono stati inviati a utenti reali.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

<a name="entry-api-uo-messenger-2-discord-richiesta-di-interruzione-da-parte-dellutente-selezionato---funzione-script"></a>
#### 2. Discord: richiesta di interruzione da parte dell'utente selezionato - Funzione script

**Parametri e flusso di esecuzione:**

- Inserisci il tuo canale e ID mittente consentito. true significa che questo controllo ha ricevuto da lui il testo stop; l'esempio in sé non ferma il movimento. Questo risultato può essere utilizzato nella propria condizione di ciclo di lavoro.
- Hai bisogno delle tue impostazioni del bot. Gli esempi vengono testati con risposte ai test locali; non sono stati inviati a utenti reali.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-messenger-3-carica-le-impostazioni-del-ricevitore-dal-file-json---classe-script"></a>
#### 3. Carica le impostazioni del ricevitore dal file JSON - classe script

**Parametri e flusso di esecuzione:**

- System.Text.Json legge la porta locale/publicUrl. Il token viene archiviato in un file locale separato; gli invii effettivi non vengono eseguiti da questo esempio. È selezionato Trusted SenderId, non testo in entrata arbitrario.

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-messenger-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-messenger-uomessengerprovider--uomessengerstring"></a>
#### `UO.Messenger(provider)` — `UO.Messenger(String)`

**Parametri:** `provider` (String)

**Risultato:** `dynamic` / `Object`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionRuntime.CreateMessenger`](IT-Runtime-Helpers-E#helper-e67c5ad95c8134c0).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private InjectionObject CreateMessenger(string provider)
        {
            var owner=NativeScriptResourceScope.Current??throw new StatementFailedException("Create messenger objects inside an active C# script execution.");owner.Checkpoint();
            var client=MessengerFactory!=null?MessengerFactory(provider,()=>owner.Cancellation,owner.Checkpoint):new Messaging.MessengerClient(provider,()=>owner.Cancellation,owner.Checkpoint);
            var resource=new MessengerObject(client,owner.Forget,file=>Path.GetFullPath(Path.Combine(paths.ScriptPath??string.Empty,file)));owner.Track(resource);return resource;
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mobilecanberenamed"></a>

[Українська](UO-Commands-23#entry-api-uo-mobilecanberenamed) · [Русский](RU-UO-Commands-23#entry-api-uo-mobilecanberenamed) · [English](EN-UO-Commands-18#entry-api-uo-mobilecanberenamed) · [Deutsch](DE-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [Français](FR-UO-Commands-20#entry-api-uo-mobilecanberenamed) · [Italiano](IT-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [Español](ES-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-mobilecanberenamed) · [日本語](JA-UO-Commands-21#entry-api-uo-mobilecanberenamed) · [한국어](KO-UO-Commands-20#entry-api-uo-mobilecanberenamed)

<a name="entry-api-uo-mobilecanberenamed-uomobilecanberenamed"></a>
## UO.MobileCanBeRenamed

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-mobilecanberenamed-firme-c"></a>
### Firme C

```csharp
int UO.MobileCanBeRenamed(object? mobID);
```

Controlla il segno noto del client della capacità di rinominare mobile.

<a name="entry-api-uo-mobilecanberenamed-parametri"></a>
### Parametri

- `mobID` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. L'argomento è obbligatorio; per te, supera self.

<a name="entry-api-uo-mobilecanberenamed-valore-restituito"></a>
### Valore restituito

int 1 - caricato mobile ha l'attributo IsRenamable. int 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o eliminato. Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-mobilecanberenamed-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

<a name="entry-api-uo-mobilecanberenamed-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-mobilecanberenamed-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.MobileCanBeRenamed("self");
UO.Print("MobileCanBeRenamed: " + Convert.ToString(result));
```

<a name="entry-api-uo-mobilecanberenamed-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- L'argomento self seleziona esplicitamente il suo carattere. stato - solo 1/0.
- Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

```csharp
var state = UO.MobileCanBeRenamed("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-mobilecanberenamed-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- IsNpc esclude soggetto e oggetto sconosciuto. target memorizza un singolo serial anziché un riferimento live a un lasttarget mutevole.
- Il risultato si riferisce al campo IsRenamable. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.MobileCanBeRenamed(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-mobilecanberenamed-3-confronta-lo-stato-prima-e-dopo-la-pausa-classe-di-script"></a>
#### 3. Confronta lo stato prima e dopo la pausa: classe di script

**Parametri e flusso di esecuzione:**

- UO.Wait(500): pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
- Vengono confrontate due immagini. Le modifiche intermedie potrebbero non essere perse e questa non è una sottoscrizione continua agli eventi del server.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.MobileCanBeRenamed(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.MobileCanBeRenamed(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mobilecanberenamed-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-mobilecanberenamed-uomobilecanberenamedmobid--uomobilecanberenamedany"></a>
#### `UO.MobileCanBeRenamed(mobID)` — `UO.MobileCanBeRenamed(Any)`

**Parametri:** `mobID` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-4#helper-4af8e6f6754d7046).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](IT-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-morph"></a>

[Українська](UO-Commands-23#entry-api-uo-morph) · [Русский](RU-UO-Commands-23#entry-api-uo-morph) · [English](EN-UO-Commands-18#entry-api-uo-morph) · [Deutsch](DE-UO-Commands-19#entry-api-uo-morph) · [Français](FR-UO-Commands-20#entry-api-uo-morph) · [Italiano](IT-UO-Commands-19#entry-api-uo-morph) · [Español](ES-UO-Commands-19#entry-api-uo-morph) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-morph) · [日本語](JA-UO-Commands-21#entry-api-uo-morph) · [한국어](KO-UO-Commands-20#entry-api-uo-morph)

<a name="entry-api-uo-morph-uomorph"></a>
## UO.Morph

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-morph-firme-c"></a>
### Firme C

```csharp
void UO.Morph(object? @type);
```

Cambia localmente il graphic del personaggio corrente.

<a name="entry-api-uo-morph-parametri"></a>
### Parametri

- `type` - int body graphic o la stringa type risolta da ResolveType. 0 ripristina graphic salvato con il primo Morph; un numero diverso da zero viene ridotto a ushort.

<a name="entry-api-uo-morph-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="entry-api-uo-morph-comportamento"></a>
### Comportamento

- Bridge.Morph senza Player non cambia nulla. La prima volta che viene chiamato, salva _originalGraphic, quindi lo assegna a Player.Graphic. Aggiornamenti runtime ticksAnim=Timer anche se manca il Player.
- Si tratta di un'apparizione locale, non di una trasformazione del server o di un cambiamento nella razza/nelle abilità disponibili. I valori esterni a ushort non vengono controllati da questa funzione bridge e vengono ridotti a 16 bit.

<a name="entry-api-uo-morph-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-morph-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="entry-api-uo-morph-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cambia localmente il graphic del personaggio corrente.

```csharp
UO.Morph("0x0190");
```

<a name="entry-api-uo-morph-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.Morph senza Player non cambia nulla. La prima volta che viene chiamato, salva _originalGraphic, quindi lo assegna a Player.Graphic. Aggiornamenti runtime ticksAnim=Timer anche se manca il Player.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Morph(0);
    return null;
}
```

<a name="entry-api-uo-morph-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Si tratta di un'apparizione locale, non di una trasformazione del server o di un cambiamento nella razza/nelle abilità disponibili. I valori esterni a ushort non vengono controllati da questa funzione bridge e vengono ridotti a 16 bit.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-morph-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-morph-uomorphtype--uomorphinteger"></a>
#### `UO.Morph(type)` — `UO.Morph(Integer)`

**Parametri:** `type` (Integer/String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](IT-Runtime-Helpers-6#helper-602327d3972ac4dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](IT-Runtime-Helpers-1#helper-1cd0af3bc01b64c1): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a name="entry-api-uo-morph-uomorphtype--uomorphstring"></a>
#### `UO.Morph(type)` — `UO.Morph(String)`

**Parametri:** `type` (Integer/String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](IT-Runtime-Helpers-5#helper-5a9beab88b0c9f6f).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](IT-Runtime-Helpers-6#helper-602327d3972ac4dc): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveboat"></a>

[Українська](UO-Commands-23#entry-api-uo-moveboat) · [Русский](RU-UO-Commands-23#entry-api-uo-moveboat) · [English](EN-UO-Commands-18#entry-api-uo-moveboat) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveboat) · [Français](FR-UO-Commands-20#entry-api-uo-moveboat) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveboat) · [Español](ES-UO-Commands-19#entry-api-uo-moveboat) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveboat) · [日本語](JA-UO-Commands-21#entry-api-uo-moveboat) · [한국어](KO-UO-Commands-20#entry-api-uo-moveboat)

<a name="entry-api-uo-moveboat-uomoveboat"></a>
## UO.MoveBoat

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-moveboat-firme-c"></a>
### Firme C

```csharp
void UO.MoveBoat(object? direction, object? speed);
```

Richiede la direzione e la velocità della barca.

<a name="entry-api-uo-moveboat-parametri"></a>
### Parametri

- `direction` - int, bit bassi 3 specificano la direzione 0..7: N,NE,E,SE,S,SW,W,NW.
- `speed` - int, limitato a 0..255 e ridotto a byte; 0—richiesta di arresto. Codice del protocollo, non velocità in celle/secondo.

<a name="entry-api-uo-moveboat-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="entry-api-uo-moveboat-comportamento"></a>
### Comportamento

- Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direzione&7), clamp(velocità,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.
- Non sposta il personaggio attraverso Pathfinder, non attende un passo e non restituisce le coordinate della barca. Il server può rifiutare la richiesta.

<a name="entry-api-uo-moveboat-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-moveboat-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="entry-api-uo-moveboat-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede la direzione e la velocità della barca.

```csharp
UO.MoveBoat(0, 1);
```

<a name="entry-api-uo-moveboat-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direzione&7), clamp(velocità,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="entry-api-uo-moveboat-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non sposta il personaggio attraverso Pathfinder, non attende un passo e non restituisce le coordinate della barca. Il server può rifiutare la richiesta.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveboat-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-moveboat-uomoveboatdirection-speed--uomoveboatanyany"></a>
#### `UO.MoveBoat(direction, speed)` — `UO.MoveBoat(Any,Any)`

**Parametri:** `direction` (Any), `speed` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-7#helper-7779ba0956bfcc20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](IT-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveitem"></a>

[Українська](UO-Commands-23#entry-api-uo-moveitem) · [Русский](RU-UO-Commands-23#entry-api-uo-moveitem) · [English](EN-UO-Commands-18#entry-api-uo-moveitem) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveitem) · [Français](FR-UO-Commands-20#entry-api-uo-moveitem) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveitem) · [Español](ES-UO-Commands-19#entry-api-uo-moveitem) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveitem) · [日本語](JA-UO-Commands-21#entry-api-uo-moveitem) · [한국어](KO-UO-Commands-20#entry-api-uo-moveitem)

<a name="entry-api-uo-moveitem-uomoveitem"></a>
## UO.MoveItem

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-moveitem-firme-c"></a>
### Firme C

```csharp
int UO.MoveItem(object? id);
int UO.MoveItem(object? id, object? amount);
int UO.MoveItem(object? id, object? amount, object? targetContainer);
int UO.MoveItem(object? item, object? amount, object? container, object? x);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y);
int UO.MoveItem(object? id, object? amount, object? targetContainer, object? x, object? y, object? z);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout, object? waitConfirmation);
```

Trasporta un oggetto/pila specifico tramite serial: catturato e lasciato cadere in un contenitore o a terra.

<a name="entry-api-uo-moveitem-parametri"></a>
### Parametri

- `id` — Numero di serie di un oggetto/carattere specifico: numero, stringa esadecimale/decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; controllare Exists prima dell'azione.
- `item` — Numero di serie di un oggetto/carattere specifico: numero, stringa esadecimale/decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; controllare Exists prima dell'azione.
- `amount` — Numero di unità all'interno di uno stack. 0 o un valore negativo indica l'intero stack; il positivo è limitato dalla quantità disponibile. NON è il numero di stack che limita MassMove. L'impostazione predefinita è 0.
- `targetContainer` — Seriale del contenitore o nome del set AddObject; backpack/self/my scegli uno zaino, receiving/catchbag - SetCatchBag, e senza di esso uno zaino. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sono validi se risolti nel contenitore corretto. ground or 0 explicitly selects land; -1—the same backpack selector. Un nome sconosciuto o non specificato provoca un errore prima che l'elemento venga acquisito. Senza un argomento relativo alla destinazione, viene utilizzato lo zaino.
- `container` — Seriale del contenitore o nome del set AddObject; backpack/self/my scegli uno zaino, receiving/catchbag - SetCatchBag, e senza di esso uno zaino. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sono validi se risolti nel contenitore corretto. ground or 0 explicitly selects land; -1—the same backpack selector. Un nome sconosciuto o non specificato provoca un errore prima che l'elemento venga acquisito. Senza un argomento relativo alla destinazione, viene utilizzato lo zaino.
- `x` — Con un contenitore — X nel gump, predefinito 65535 (automatico). Quando sei a terra: mondo X, personaggio predefinito X.
- `y` — Y nel gump o nel mondo Y; il valore predefinito è 65535 per il contenitore o il carattere Y per il terreno.
- `z` — Altezza, per impostazione predefinita 0 in un contenitore o Z di un personaggio a terra.
- `timeout` — Settimo argomento: attesa massima in ms, default 1000; un valore negativo è equivalente a 0. Utilizzato solo con l'ottavo waitConfirmation=true.
- `waitConfirmation` — Ottavo argomento: true/1 include l'aspettativa di un cambiamento osservato nel mondo; false/0 (predefinito) restituisce il risultato dell'invio di una richiesta.

<a name="entry-api-uo-moveitem-valore-restituito"></a>
### Valore restituito

int 1: il client ha accettato la richiesta di acquisizione e ripristino; 0—Non è stato possibile completare la richiesta. Quando waitConfirmation=true è inoltre necessario un cambiamento osservabile nel contenitore/coordinate o una diminuzione nello stack originale. Questo non è il serial del nuovo stack e non il numero di elementi trasferiti. Il server potrebbe rifiutarsi di funzionare.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-moveitem-comportamento"></a>
### Comportamento

- Sono supportate tutte le lunghezze degli argomenti da 1 a 8. Dato x, è possibile omettere y/z: per essi vengono utilizzati i valori predefiniti descritti.
- Il nome di destinazione noto viene risolto prima dell'acquisizione. Per terra, utilizzare ground/0 esplicitamente; un errore di battitura nel nome non dovrebbe gettare l'oggetto sul pavimento.
- L'oggetto può trovarsi in un baule, in una borsa o in uno zaino: ground imposta la destinazione a terra, indipendentemente dal contenitore originale. Il primo argomento specifica il serial dell'oggetto stesso, non il baule o type. La squadra esegue il contrasto da sola; Non è necessario afferrare prima l'oggetto con il mouse.
- Quando DropCheckCoord è acceso, lo scarico a terra oltre le due celle viene rifiutato. Il server controlla inoltre la disponibilità di spazio. X/Y sono celle della mappa, non pixel Gump; Z: altezza della superficie selezionata, incluso il negativo. Per un contenitore, X/Y indica ancora la posizione all'interno del suo gump.
- In attesa di conferma utilizza lo stato del mondo del cliente: per una pila parziale - una diminuzione della quantità, per l'intero - un contenitore, per il terreno un altro X/Y/Z. All'interno del contenitore, la posizione esatta della gomma non è confermata da questa aspettativa; la scomparsa/l'unione di stack può complicare la verifica.
- Questa non è una conferma di una transazione separata ID. Se l'oggetto era già nello stesso contenitore, la corrispondenza del contenitore non dimostra una nuova mossa all'interno del gump.

<a name="entry-api-uo-moveitem-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-moveitem-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="entry-api-uo-moveitem-1-lintero-oggetto-nello-zaino-è-una-sceneggiatura-diretta"></a>
#### 1. L'intero oggetto nello zaino è una sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- bottino - nome AddObject; manca l'importo ed è pari a 0, la destinazione è lo zaino.
- Viene trasferito un elemento/pila, non tutti gli elementi di un determinato tipo.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="entry-api-uo-moveitem-2-parte-dello-stack-in-una-posizione-specifica-del-baule---funzione-dello-script"></a>
#### 2. Parte dello stack in una posizione specifica del baule - funzione dello script

**Parametri e flusso di esecuzione:**

- quantità=10 unità di una pila, chest è il nome del contenitore, x/y=60/70 all'interno del gump, z=0.
- La quantità non ha il valore "dieci pile" adottato da MassMove.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="entry-api-uo-moveitem-3-la-terra-sotto-il-personaggio-è-una-classe-di-scenario"></a>
#### 3. La terra sotto il personaggio è una classe di scenario

**Parametri e flusso di esecuzione:**

- ground seleziona esplicitamente il terreno; X/Y/Z mancanti sono presi dal carattere.
- Per un altro punto, passa le sue coordinate mondiali, tenendo conto della distanza e di DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="entry-api-uo-moveitem-4-dal-petto-alla-terra-accanto-al-personaggio-sceneggiatura-diretta"></a>
#### 4. Dal petto alla terra accanto al personaggio: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- ground_item - salvato serial dell'oggetto selezionato in uno scrigno aperto. Il baule originale non viene passato come parametro separato. amount=0 prende l'intero stack; ad esempio, 10 richiederà fino a dieci unità di questo stack.
- ground seleziona chiaramente il terreno. x/y — coordinate assolute della cella una cella lungo X dal carattere; z è preso dal carattere ed è adatto se la superficie adiacente è alla stessa altezza. Su una scala, un tavolo o un altro pavimento, impostare l'effettivo Z della superficie desiderata.
- sent=1 significa inviare una richiesta da parte del client; senza l'ottavo parametro non è prevista la conferma del server. Il valore 0 significa che la richiesta non è riuscita. Questo è il flag numerico int 1/0: check sent != 0 oppure sent == 0; il confronto con bool non è valido.
- Per resettarsi direttamente ai tuoi piedi è sufficiente UO.MoveItem('ground_item', 0, 'ground'): tutte e tre le coordinate verranno prese dal personaggio. Per posizionarlo all'interno di uno scrigno, invece di ground, specifica serial/il nome dello scrigno e le coordinate del suo gump.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitem-5-richiedi-conferma-osservabile---funzione-script"></a>
#### 5. Richiedi conferma osservabile - Funzione script

**Parametri e flusso di esecuzione:**

- timeout=1500 ms viene utilizzato perché waitConfirmation=true. x/y=-1 — posizionamento automatico.
- 0 può indicare un timeout per una richiesta che è già stata inviata. Non ripetere il trasferimento alla cieca; Si prega di verificare prima le condizioni attuali dell'articolo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveitem-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-moveitem-uomoveitemid--uomoveitemany"></a>
#### `UO.MoveItem(id)` — `UO.MoveItem(Any)`

**Parametri:** `id` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-8#helper-868ad4e4b2e9184f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount--uomoveitemanyany"></a>
#### `UO.MoveItem(id, amount)` — `UO.MoveItem(Any,Any)`

**Parametri:** `id` (Any), `amount` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-4#helper-401eee3cd0f92b94).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount-targetcontainer--uomoveitemanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer)` — `UO.MoveItem(Any,Any,Any)`

**Parametri:** `id` (Any), `amount` (Any), `targetContainer` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-8#helper-8a3ec2864d6ecb61).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x--uomoveitemanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x)` — `UO.MoveItem(Any,Any,Any,Any)`

**Parametri:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](IT-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y--uomoveitemanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y)` — `UO.MoveItem(Any,Any,Any,Any,Any)`

**Parametri:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](IT-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount-targetcontainer-x-y-z--uomoveitemanyanyanyanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer, x, y, z)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any)`

**Parametri:** `id` (Any), `amount` (Any), `targetContainer` (Any), `x` (Any), `y` (Any), `z` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-C#helper-c6ff602978ef5c0f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer, x, y, z })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout--uomoveitemanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](IT-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout-waitconfirmation--uomoveitemanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout, waitConfirmation)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any), `waitConfirmation` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](IT-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveitems"></a>

[Українська](UO-Commands-23#entry-api-uo-moveitems) · [Русский](RU-UO-Commands-23#entry-api-uo-moveitems) · [English](EN-UO-Commands-18#entry-api-uo-moveitems) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveitems) · [Français](FR-UO-Commands-20#entry-api-uo-moveitems) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveitems) · [Español](ES-UO-Commands-19#entry-api-uo-moveitems) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveitems) · [日本語](JA-UO-Commands-21#entry-api-uo-moveitems) · [한국어](KO-UO-Commands-20#entry-api-uo-moveitems)

<a name="entry-api-uo-moveitems-uomoveitems"></a>
## UO.MoveItems

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-moveitems-firme-c"></a>
### Firme C

```csharp
dynamic UO.MoveItems(object? container, object? itemsType, object? itemsColor, object? moveIntoID, object? x, object? y, object? z, object? delayMS);
```

Trasferisce tutti gli oggetti idonei direttamente da un contenitore all'altro o a terra. Gli elementi sono selezionati da graphic e hue; ogni stack viene trasferito interamente. Si tratta di trasportare oggetti, non di camminare con il personaggio o di attivare interattivamente MassMove.

<a name="entry-api-uo-moveitems-parametri"></a>
### Parametri

- `container` — Numero seriale del contenitore di origine, ad esempio backpack, "backpack", nome AddObject o esadecimale-ID. Il contenuto deve essere già scaricato. 0 non è una fonte valida; ground non seleziona le cose intorno al personaggio. Per uno zaino, usa backpack anziché self.
- `itemsType` - Elemento grafico, ad esempio 0x0EED - oro. Non le cose ID e non il corpo mobile. Numero negativo o 0xFFFF - tutti i tipi. La maschera array/tipo non è accettata.
- `itemsColor` — Tonalità delle cose. -1 (o altro numero negativo) e 0xFFFF - qualsiasi; 0 - solo hue 0. Non serial e non notorietà.
- `moveIntoID` — Seriale del contenitore di destinazione o alias dell'oggetto. Per il tuo zaino - backpack. Per la terra - il numero 0 (anche ground/"ground"/UO.Ground()). La fonte e la destinazione devono essere diverse. -1 non è l'abbreviazione di backpack in questo comando. Self - serial mobile invece di sostituire automaticamente il suo zaino.
- `x` — Per un contenitore diverso da zero, la posizione ALL'INTERNO del suo gump; -1,-1 lascia il posizionamento al server. A terra - coordinate mondiali 0..65535, entrambe sono obbligatorie e non negative. Non i pixel dello schermo del mondo di gioco e non il punto finale del percorso.
- `y` — Per un contenitore diverso da zero, la posizione ALL'INTERNO del suo gump; -1,-1 lascia il posizionamento al server. A terra - coordinate mondiali 0..65535, entrambe sono obbligatorie e non negative. Non i pixel dello schermo del mondo di gioco e non il punto finale del percorso.
- `z` — Altezza del mondo quando steso a terra; utilizzare l'altitudine effettiva del sito (intervallo di protocollo -128..127). Nell'esempio del contenitore, indicare 0. Questo non è un indice del livello dell'attrezzatura.
- `delayMS` - Ritardo tra le richieste accettate in millisecondi. In realtà, max(GrabDelay, max(0, DelayMS)); c'è anche un'attesa dopo l'ultimo trasferimento inviato. 350 non significa elementi 350 e non garantisce la conferma in 350 ms.

<a name="entry-api-uo-moveitems-valore-restituito"></a>
### Valore restituito

Registrazione object? in realtà restituisce int 1/true se viene accettata almeno una richiesta di trasferimento, altrimenti 0/false. Questo non è un numero di elementi o una garanzia che TUTTE le corrispondenze verranno trasferite. Controlla il contenuto dopo che il server ha risposto. Una cancellazione di emergenza interrompe la procedura e non è necessario restituire false.

<a name="entry-api-uo-moveitems-comportamento"></a>
### Comportamento

- Sono richiesti tutti gli otto argomenti. Un elenco di figli diretti del contenitore originale viene creato una volta; Non esiste attraversamento ricorsivo. Una volta inclusa nell'elenco, la borsa viene spostata come un unico articolo insieme al suo contenuto, anziché essere disimballata.
- Prende l'intero stack attuale di ogni partita. Il limite al numero di articoli o unità non viene impostato da questo comando; per tali scenari vedere [UO.MassMove](IT-UO-Commands-18#entry-api-uo-massmove). Ignore non viene utilizzato come filtro aggiuntivo per questo campione.
- Prima di ogni azione, ricontrolla che l'articolo sia ancora nel suo contenitore originale. Il divieto di annidare un contenitore in se stesso/discendente e l'indisponibilità dell'articolo potrebbero comportare un salto. Una coda non è una transazione: le azioni già inviate non vengono ripristinate.
- Se source=0, sorgente/destinazione identica o terra con X/Y negativi, restituisce 0 e segnala un errore. Il server determina la risoluzione, la portata, la capacità e il risultato finale. Non eseguire contemporaneamente altre operazioni con gli oggetti sollevati.

<a name="entry-api-uo-moveitems-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-moveitems-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-moveitems-1-raccogli-loro-dal-forziere-selezionato-in-uno-zaino---sceneggiatura-diretta"></a>
#### 1. Raccogli l'oro dal forziere selezionato in uno zaino - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0x0EED - type oro; - da 1 a ItemsColor - qualsiasi hue. -1,-1 dopo backpack è la posizione automatica nel gump, non a terra. 350 ms - il ritardo minimo desiderato, tenendo conto di GrabDelay. Tutte le pile d'oro diritte vengono prese intere.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitems-2-posiziona-le-bende-nella-posizione-specificata-della-gengiva-toracica---funzione-script"></a>
#### 2. Posiziona le bende nella posizione specificata della gengiva toracica - funzione script

**Parametri e flusso di esecuzione:**

- 0x0E21 - bende, non il corpo umano. backpack è la fonte, la destinazione è serial del baule. Tutte le partite sono dirette ad un punto 30,40; il server può unire gli stack o modificare la posizione.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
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

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitems-3-posiziona-tutte-le-pile-diritte-del-type-selezionato-fianco-a-fianco-sul-terreno---classe-dello-scenario"></a>
#### 3. Posiziona tutte le pile diritte del type selezionato fianco a fianco sul terreno - classe dello scenario

**Parametri e flusso di esecuzione:**

- itemType specifica la tipologia, non la quantità; tutte le sue pile diritte vengono trasportate in uno zaino. X+1/Y/Z è un esempio di punto adiacente alla stessa altezza: per una pendenza/muro selezionare la coordinata corretta. Per la modalità mondiale è richiesta l'assegnazione 0. true indica solo una richiesta accettata, non uno zaino liberato.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveitems-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-moveitems-uomoveitemscontainer-itemstype-itemscolor-moveintoid-x-y-z-delayms--uomoveitemsanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItems(container, itemsType, itemsColor, moveIntoID, x, y, z, delayMS)` — `UO.MoveItems(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `container` (Any), `itemsType` (Any), `itemsColor` (Any), `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any), `delayMS` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-4#helper-4bd96a4eb4b62879).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](IT-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveoff"></a>

<a name="entry-api-uo-moveoff-uomoveoff"></a>
## UO.MoveOff

[Українська](UO-Topic-movement#uo-moveoff) · [Русский](RU-UO-Topic-movement#uo-moveoff) · [English](EN-UO-Topic-movement#uo-moveoff) · [Deutsch](DE-UO-Topic-movement#uo-moveoff) · [Français](FR-UO-Topic-movement#uo-moveoff) · [Italiano](IT-UO-Topic-movement#uo-moveoff) · [Español](ES-UO-Topic-movement#uo-moveoff) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveoff) · [日本語](JA-UO-Topic-movement#uo-moveoff) · [한국어](KO-UO-Topic-movement#uo-moveoff)

<a name="entry-api-uo-moveoff-uo-moveoff-firme-c"></a>
<a name="entry-api-uo-moveoff-firme-c"></a>
### Firme C

```csharp
void UO.MoveOff();
```


<a name="entry-api-uo-moveoff-uo-moveoff-parametri"></a>
<a name="entry-api-uo-moveoff-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-moveoff-uo-moveoff-valore-restituito"></a>
<a name="entry-api-uo-moveoff-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

<a name="entry-api-uo-moveoff-uo-moveoff-comportamento"></a>
<a name="entry-api-uo-moveoff-comportamento"></a>
### Comportamento

- Modifica il flag MoveEnabled nello stato di runtime. Questo non è un blocco caratteri universale: MoveXYZ, Step e mouse non sono controllati da questo flag.
- MoveOff non arresta un Pathfinder già in esecuzione; richiede MoverStop.
- L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato. Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

<a name="entry-api-uo-moveoff-uo-moveoff-script-c-autonomi"></a>
<a name="entry-api-uo-moveoff-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-moveoff-uo-moveoff-esempio-semplice"></a>
<a name="entry-api-uo-moveoff-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="entry-api-uo-moveoff-uo-moveoff-1-modifica-risoluzione-passaggio-chiave---script-diretto"></a>
<a name="entry-api-uo-moveoff-1-modifica-risoluzione-passaggio-chiave---script-diretto"></a>
#### 1. Modifica risoluzione passaggio chiave - Script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.

```csharp
UO.MoveOff();
```

<a name="entry-api-uo-moveoff-uo-moveoff-3-disattiva-i-passaggi-e-rimuovi-il-percorso-automatico-separatamente---classe-di-script"></a>
<a name="entry-api-uo-moveoff-3-disattiva-i-passaggi-e-rimuovi-il-percorso-automatico-separatamente---classe-di-script"></a>
#### 3. Disattiva i passaggi e rimuovi il percorso automatico separatamente - classe di script

**Parametri e flusso di esecuzione:**

- Le due squadre controllano diversi meccanismi di movimento.
- Move() legge il percorso automatico; non considerarlo un test di MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveoff-uo-moveoff-implementazione-del-comando"></a>
<a name="entry-api-uo-moveoff-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-moveoff-uo-moveoff-uomoveoff--uomoveoff"></a>
<a name="entry-api-uo-moveoff-uomoveoff--uomoveoff"></a>
#### `UO.MoveOff()` — `UO.MoveOff()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](IT-Runtime-Helpers-E#helper-ea8c1cf03da978bf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](IT-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(false)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveoff-uo-moveon"></a>


<a name="entry-api-uo-moveon"></a>

<a name="entry-api-uo-moveon-uomoveon"></a>
## UO.MoveOn

[Українська](UO-Topic-movement#uo-moveon) · [Русский](RU-UO-Topic-movement#uo-moveon) · [English](EN-UO-Topic-movement#uo-moveon) · [Deutsch](DE-UO-Topic-movement#uo-moveon) · [Français](FR-UO-Topic-movement#uo-moveon) · [Italiano](IT-UO-Topic-movement#uo-moveon) · [Español](ES-UO-Topic-movement#uo-moveon) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveon) · [日本語](JA-UO-Topic-movement#uo-moveon) · [한국어](KO-UO-Topic-movement#uo-moveon)

<a name="entry-api-uo-moveon-uo-moveon-firme-c"></a>
<a name="entry-api-uo-moveon-firme-c"></a>
### Firme C

```csharp
void UO.MoveOn();
```


<a name="entry-api-uo-moveon-uo-moveon-parametri"></a>
<a name="entry-api-uo-moveon-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-moveon-uo-moveon-valore-restituito"></a>
<a name="entry-api-uo-moveon-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

<a name="entry-api-uo-moveon-uo-moveon-comportamento"></a>
<a name="entry-api-uo-moveon-comportamento"></a>
### Comportamento

- Modifica il flag MoveEnabled nello stato di runtime. Questo non è un blocco caratteri universale: MoveXYZ, Step e mouse non sono controllati da questo flag.
- MoveOff non arresta un Pathfinder già in esecuzione; richiede MoverStop.
- L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato. Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

<a name="entry-api-uo-moveon-uo-moveon-script-c-autonomi"></a>
<a name="entry-api-uo-moveon-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-moveon-uo-moveon-esempio-semplice"></a>
<a name="entry-api-uo-moveon-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="entry-api-uo-moveon-uo-moveon-1-modifica-risoluzione-passaggio-chiave---script-diretto"></a>
<a name="entry-api-uo-moveon-1-modifica-risoluzione-passaggio-chiave---script-diretto"></a>
#### 1. Modifica risoluzione passaggio chiave - Script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.

```csharp
UO.MoveOn();
```

<a name="entry-api-uo-moveon-uo-moveon-implementazione-del-comando"></a>
<a name="entry-api-uo-moveon-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-moveon-uo-moveon-uomoveon--uomoveon"></a>
<a name="entry-api-uo-moveon-uomoveon--uomoveon"></a>
#### `UO.MoveOn()` — `UO.MoveOn()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOn`](IT-Runtime-Helpers-3#helper-390b4557b5fb67a5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](IT-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveon-uo-movexy"></a>


<a name="entry-api-uo-moverstop"></a>

<a name="entry-api-uo-moverstop-uomoverstop"></a>
## UO.MoverStop

[Українська](UO-Topic-movement#uo-moverstop) · [Русский](RU-UO-Topic-movement#uo-moverstop) · [English](EN-UO-Topic-movement#uo-moverstop) · [Deutsch](DE-UO-Topic-movement#uo-moverstop) · [Français](FR-UO-Topic-movement#uo-moverstop) · [Italiano](IT-UO-Topic-movement#uo-moverstop) · [Español](ES-UO-Topic-movement#uo-moverstop) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moverstop) · [日本語](JA-UO-Topic-movement#uo-moverstop) · [한국어](KO-UO-Topic-movement#uo-moverstop)

<a name="entry-api-uo-moverstop-uo-moverstop-firme-c"></a>
<a name="entry-api-uo-moverstop-firme-c"></a>
### Firme C

```csharp
void UO.MoverStop();
```

Interrompe il percorso automatico di Pathfinder.

<a name="entry-api-uo-moverstop-uo-moverstop-parametri"></a>
<a name="entry-api-uo-moverstop-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-moverstop-uo-moverstop-valore-restituito"></a>
<a name="entry-api-uo-moverstop-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

<a name="entry-api-uo-moverstop-uo-moverstop-comportamento"></a>
<a name="entry-api-uo-moverstop-comportamento"></a>
### Comportamento

- Rimuove il movimento automatico locale. I passaggi già inviati e le conferme del server non vengono richiamati.
- Questo non è TerminateAll: l'esecuzione delle restanti righe di script e di altre procedure continua.

<a name="entry-api-uo-moverstop-uo-moverstop-script-c-autonomi"></a>
<a name="entry-api-uo-moverstop-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-moverstop-uo-moverstop-esempio-semplice"></a>
<a name="entry-api-uo-moverstop-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="entry-api-uo-moverstop-uo-moverstop-1-rimuovi-percorso---script-diretto"></a>
<a name="entry-api-uo-moverstop-1-rimuovi-percorso---script-diretto"></a>
#### 1. Rimuovi percorso - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Il comando non restituisce un codice di successo.

```csharp
UO.MoverStop();
```

<a name="entry-api-uo-moverstop-uo-moverstop-2-fermati-solo-quando-il-percorso-è-attivo---funzione-script"></a>
<a name="entry-api-uo-moverstop-2-fermati-solo-quando-il-percorso-è-attivo---funzione-script"></a>
#### 2. Fermati solo quando il percorso è attivo - funzione script

**Parametri e flusso di esecuzione:**

- Move() legge il movimento automatico.
- Print — messaggio di script locale; non è una conferma del server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moverstop-uo-moverstop-3-smetti-di-muoverti-e-controlla-la-posizione---classe-di-script"></a>
<a name="entry-api-uo-moverstop-3-smetti-di-muoverti-e-controlla-la-posizione---classe-di-script"></a>
#### 3. Smetti di muoverti e controlla la posizione - classe di script

**Parametri e flusso di esecuzione:**

- UO.Wait=100 ms consente al client di elaborare gli eventi successivi.
- Dopo l'arresto le coordinate vengono lette separatamente; il ritardo non garantisce la ricezione di tutti i riconoscimenti di rete.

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moverstop-uo-moverstop-implementazione-del-comando"></a>
<a name="entry-api-uo-moverstop-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-moverstop-uo-moverstop-uomoverstop--uomoverstop"></a>
<a name="entry-api-uo-moverstop-uomoverstop--uomoverstop"></a>
#### `UO.MoverStop()` — `UO.MoverStop()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-C#helper-cb77bbb81037f93d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](IT-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moverstop-uo-moving"></a>


<a name="entry-api-uo-moving"></a>

<a name="entry-api-uo-moving-uomoving"></a>
## UO.Moving

[Українська](UO-Topic-movement#uo-moving) · [Русский](RU-UO-Topic-movement#uo-moving) · [English](EN-UO-Topic-movement#uo-moving) · [Deutsch](DE-UO-Topic-movement#uo-moving) · [Français](FR-UO-Topic-movement#uo-moving) · [Italiano](IT-UO-Topic-movement#uo-moving) · [Español](ES-UO-Topic-movement#uo-moving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moving) · [日本語](JA-UO-Topic-movement#uo-moving) · [한국어](KO-UO-Topic-movement#uo-moving)

<a name="entry-api-uo-moving-uo-moving-firme-c"></a>
<a name="entry-api-uo-moving-firme-c"></a>
### Firme C

```csharp
int UO.Moving();
```

Legge lo spostamento attuale del personaggio sulla mappa del client.

<a name="entry-api-uo-moving-uo-moving-parametri"></a>
<a name="entry-api-uo-moving-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-moving-uo-moving-valore-restituito"></a>
<a name="entry-api-uo-moving-valore-restituito"></a>
### Valore restituito

Restituisce un intero. `1` indica un passo verso un’altra casella. `0` indica che il personaggio è fermo, si gira sul posto o attende il calcolo del percorso.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-moving-uo-moving-comportamento"></a>
<a name="entry-api-uo-moving-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-moving-uo-moving-script-c-autonomi"></a>
<a name="entry-api-uo-moving-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-moving-uo-moving-esempio-semplice"></a>
<a name="entry-api-uo-moving-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="entry-api-uo-moving-uo-moving-1-controlla-il-tuo-stato---script-diretto"></a>
<a name="entry-api-uo-moving-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo — numero 1 o 0; Il testo del messaggio serve come esempio di elaborazione del ramo.
- Restituisce un intero. `1` indica un passo verso un’altra casella. `0` indica che il personaggio è fermo, si gira sul posto o attende il calcolo del percorso.

```csharp
var active = UO.Moving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moving-uo-moving-2-il-controllo-della-presenza-di-un-personaggio-è-una-funzione-della-sceneggiatura"></a>
<a name="entry-api-uo-moving-2-il-controllo-della-presenza-di-un-personaggio-è-una-funzione-della-sceneggiatura"></a>
#### 2. Il controllo della presenza di un personaggio è una funzione della sceneggiatura

**Parametri e flusso di esecuzione:**

- Il comando non ha argomenti oggetto: anche dopo Exists(self), legge solo il proprio stato.
- Exists(self) controlla il carico del giocatore separatamente dal flag richiesto. Il mondo può cambiare tra un controllo e l'altro.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.Moving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moving-uo-moving-3-nota-il-cambiamento-di-stato-senza-attendere-indefinitamente-classe-di-script"></a>
<a name="entry-api-uo-moving-3-nota-il-cambiamento-di-stato-senza-attendere-indefinitamente-classe-di-script"></a>
#### 3. Nota il cambiamento di stato senza attendere indefinitamente: classe di script

**Parametri e flusso di esecuzione:**

- Le due chiamate senza argomenti leggono self; UO.Wait(500) - pausa per mezzo secondo.
- Vengono confrontate due istantanee di flag. Le transizioni tra le inquadrature possono essere saltate; non è un abbonamento a tutti gli eventi del server.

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
        var before = UO.Moving();
        await Delay(500);
        var after = UO.Moving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moving-uo-moving-implementazione-del-comando"></a>
<a name="entry-api-uo-moving-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-moving-uo-moving-uomoving--uomoving"></a>
<a name="entry-api-uo-moving-uomoving--uomoving"></a>
#### `UO.Moving()` — `UO.Moving()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Moving]`](IT-Runtime-Helpers-F#helper-f340681abf4115e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](IT-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsMoving()
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](IT-API-UO-LimitMove) — Limite della distanza di movimento. UO.LimitMove controlla la distanza: 2000 per impostazione iniziale, zero senza limite. Non esistono limiti nascosti di 4096 passi/nodi o 10000 nodi. Il lavoro procede in sezioni interrompibili. GetPathArray rispetta la soglia di stamina moveThroughNPC e moveOpenDoor.


<a name="entry-api-uo-msg"></a>

[Українська](UO-Commands-23#entry-api-uo-msg) · [Русский](RU-UO-Commands-23#entry-api-uo-msg) · [English](EN-UO-Commands-18#entry-api-uo-msg) · [Deutsch](DE-UO-Commands-19#entry-api-uo-msg) · [Français](FR-UO-Commands-20#entry-api-uo-msg) · [Italiano](IT-UO-Commands-19#entry-api-uo-msg) · [Español](ES-UO-Commands-19#entry-api-uo-msg) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-msg) · [日本語](JA-UO-Commands-21#entry-api-uo-msg) · [한국어](KO-UO-Commands-20#entry-api-uo-msg)

<a name="entry-api-uo-msg-uomsg"></a>
## UO.Msg

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-msg-firme-c"></a>
### Firme C

```csharp
void UO.Msg(object? message);
```

Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="entry-api-uo-msg-parametri"></a>
### Parametri

<a name="entry-api-uo-msg-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="entry-api-uo-msg-comportamento"></a>
### Comportamento

- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- `UO.Print` aggiunge una nuova voce al registro dei messaggi del gioco: prima leggi o salva la stringa/risultato di ricerca desiderato, quindi registra il messaggio diagnostico. In un ciclo veloce, registra i messaggi quando si verificano le modifiche anziché a ogni iterazione.
- Senza colore, viene utilizzato hue 0x03B2. UO.Print(text, color) accetta prima il testo; UO.ColorPrint(color, text) – colora prima.
- Nonostante la parola Server nel nome o la somiglianza con un messaggio di rete, il comando stampa solo testo locale. Per parlare al mondo, usa UO.Say.
- [UO.Print](IT-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](IT-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](IT-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](IT-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-msg-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-msg-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata senza valore restituito (`void`). Il testo del messaggio è indicato direttamente nella chiamata.

```csharp
UO.Msg("Hello from C#");
```

<a name="entry-api-uo-msg-1-breve-relazione---sceneggiatura-diretta"></a>
#### 1. Breve relazione - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- elaborato=12 — numero demo di elementi già elaborati. Convert.ToString lo trasforma in una stringa. Questo esempio riporta solo un numero; non trasferisce gli oggetti stessi.

```csharp
var processed = 12;
UO.Msg("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-msg-2-avviso-di-sovraccarico---funzione-script"></a>
#### 2. Avviso di sovraccarico - Funzione script

**Parametri e flusso di esecuzione:**

- Vengono letti il ​​peso e il massimo del personaggio. Un massimo pari a zero/sconosciuto non è considerato un sovraccarico. Se peso >= massimo, viene stampata una riga e Principale termina; gli oggetti non vengono buttati via.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Msg("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-msg-3-segnala-solo-modifiche-del-peso-classe-di-script"></a>
#### 3. Segnala solo modifiche del peso: classe di script

**Parametri e flusso di esecuzione:**

- Main ricorda il peso, attende 1000 millisecondi e chiama il ReportWeight completamente dichiarato. L'assistente stampa solo se il peso è cambiato e restituisce il nuovo peso per il controllo successivo. Di per sé non crea un ciclo infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Msg("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-msg-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-msg-uomsgmessage--uomsgstring"></a>
#### `UO.Msg(message)` — `UO.Msg(String)`

**Parametri:** `message` (String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Msg`](IT-Runtime-Helpers-0#helper-0153fb60b97570b9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](IT-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-name"></a>

[Українська](UO-Commands-23#entry-api-uo-name) · [Русский](RU-UO-Commands-23#entry-api-uo-name) · [English](EN-UO-Commands-18#entry-api-uo-name) · [Deutsch](DE-UO-Commands-19#entry-api-uo-name) · [Français](FR-UO-Commands-20#entry-api-uo-name) · [Italiano](IT-UO-Commands-19#entry-api-uo-name) · [Español](ES-UO-Commands-19#entry-api-uo-name) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-name) · [日本語](JA-UO-Commands-21#entry-api-uo-name) · [한국어](KO-UO-Commands-20#entry-api-uo-name)

<a name="entry-api-uo-name-uoname"></a>
## UO.Name

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-name-firme-c"></a>
### Firme C

```csharp
string UO.Name();
```

Legge il nome del personaggio.

<a name="entry-api-uo-name-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-name-valore-restituito"></a>
### Valore restituito

string è un nome noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o nessun oggetto. Questo non è serial o un percorso del profilo. Il nome/titolo del gioco non è tradotto dalla lingua IDE.

<a name="entry-api-uo-name-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-name-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-name-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="entry-api-uo-name-1-mostra-testo-dopo-il-login---script-diretto"></a>
#### 1. Mostra testo dopo il login - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono parametri: viene letto self.
- La stringa vuota viene gestita in modo esplicito; questo non è il testo "0".

```csharp
var text = UO.Name();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-name-2-aggiungi-testo-al-messaggio-di-registro---funzione-script"></a>
#### 2. Aggiungi testo al messaggio di registro - funzione script

**Parametri e flusso di esecuzione:**

- Il tuo carattere viene letto, il valore viene memorizzato come una linea.
- L'operatore + unisce le stringhe; Convert.ToString non è necessario per questo risultato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="entry-api-uo-name-3-confronta-due-istantanee-classe-scenario"></a>
#### 3. Confronta due istantanee: classe scenario

**Parametri e flusso di esecuzione:**

- Entrambi i bandi si riferiscono a self; UO.Wait imposta la pausa 1000 ms.
- La differenza potrebbe significare aggiornare i dati o lasciare il mondo. L'esempio non modifica il nome o il titolo.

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
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-name-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-name-uoname--uoname"></a>
#### `UO.Name()` — `UO.Name()`

**Parametri:** Nessun parametro.

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`](IT-Runtime-Helpers-3#helper-32330721e3724d05).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](IT-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](IT-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-notoriety"></a>

[Українська](UO-Commands-23#entry-api-uo-notoriety) · [Русский](RU-UO-Commands-24#entry-api-uo-notoriety) · [English](EN-UO-Commands-18#entry-api-uo-notoriety) · [Deutsch](DE-UO-Commands-19#entry-api-uo-notoriety) · [Français](FR-UO-Commands-20#entry-api-uo-notoriety) · [Italiano](IT-UO-Commands-19#entry-api-uo-notoriety) · [Español](ES-UO-Commands-19#entry-api-uo-notoriety) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-notoriety) · [日本語](JA-UO-Commands-21#entry-api-uo-notoriety) · [한국어](KO-UO-Commands-20#entry-api-uo-notoriety)

<a name="entry-api-uo-notoriety-uonotoriety"></a>
## UO.Notoriety

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-notoriety-firme-c"></a>
### Firme C

```csharp
int UO.Notoriety();
```

Legge la reputazione del personaggio dal modello cliente.

<a name="entry-api-uo-notoriety-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-notoriety-valore-restituito"></a>
### Valore restituito

int — 0=sconosciuto, 1=innocente, 2=alleato, 3=grigio, 4=criminale, 5=nemico, 6=assassino, 7=invulnerabile. Questo è un codice di stato, non hue, karma o fama. Sconosciuto mobile dà 0.

<a name="entry-api-uo-notoriety-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-notoriety-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-notoriety-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(result));
```

<a name="entry-api-uo-notoriety-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La reputazione del personaggio è conservata in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(value));
```

<a name="entry-api-uo-notoriety-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La reputazione del personaggio viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Notoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-notoriety-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
#### 3. Guarda il cambiamento in un secondo: lezione di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. UO.Wait(1000) dà una pausa in millisecondi tra gli scatti.
- Il cambiamento confrontato è la reputazione del personaggio. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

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
        var before = UO.Notoriety();
        await Delay(1000);
        var after = UO.Notoriety();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-notoriety-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-notoriety-uonotoriety--uonotoriety"></a>
#### `UO.Notoriety()` — `UO.Notoriety()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`](IT-Runtime-Helpers-3#helper-3f96de6c201325eb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](IT-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpbutton"></a>

[Українська](UO-Commands-23#entry-api-uo-numgumpbutton) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpbutton) · [English](EN-UO-Commands-18#entry-api-uo-numgumpbutton) · [Deutsch](DE-UO-Commands-19#entry-api-uo-numgumpbutton) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpbutton) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpbutton) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpbutton) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-numgumpbutton) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpbutton) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpbutton)

<a name="entry-api-uo-numgumpbutton-uonumgumpbutton"></a>
## UO.NumGumpButton

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-numgumpbutton-firme-c"></a>
### Firme C

```csharp
int UO.NumGumpButton(object? gumpIndex, object? value);
```

Attiva un pulsante gump del server esistente in base all'indice rigoroso della finestra e all'esatto ButtonID.

<a name="entry-api-uo-numgumpbutton-parametri"></a>
### Parametri

- `gumpIndex` — Obbligatorio int — indice del server attivo gump, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; controlla GetGumpID/GetGumpSerial prima di agire.
- `value` - int - ButtonID dalla descrizione di un pulsante normale. Non il numero di riga, non il pulsante graphic, non il GumpID.

<a name="entry-api-uo-numgumpbutton-valore-restituito"></a>
### Valore restituito

int (bool) - 1, se la finestra e il pulsante vengono trovati e viene eseguita l'azione locale; 0 se non è presente alcuna finestra/pulsante. Anche la modifica della pagina restituisce 1. Questa non è una conferma dell'elaborazione del server.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-numgumpbutton-comportamento"></a>
### Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Il pulsante SwitchPage cambia la pagina localmente. Il pulsante Attiva provoca una risposta goffa; la finestra di solito si chiude. A differenza di SendGumpSelect, questo comando richiede un ButtonID esistente nell'albero di controllo.

<a name="entry-api-uo-numgumpbutton-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-numgumpbutton-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.NumGumpButton(0, 77);
UO.Print("NumGumpButton: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpbutton-1-premi-un-pulsante-noto-script-diretto"></a>
#### 1. Premi un pulsante noto: script diretto

**Parametri e flusso di esecuzione:**

- 0 è l'indice della finestra, 77 è un esempio ButtonID dell'ispettore. Il tuo modulo ha bisogno del suo vero ID.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpbutton-2-controlla-prima-il-tipo-di-finestra-funzione-script"></a>
#### 2. Controlla prima il tipo di finestra: funzione script

**Parametri e flusso di esecuzione:**

- 0x12345678 è il GumpID previsto, 100 è il ButtonID. Questi due numeri appartengono a spazi diversi ID.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpbutton-3-cambia-la-casella-di-controllo-prima-del-pulsante---classe-di-script"></a>
#### 3. Cambia la casella di controllo prima del pulsante - Classe di script

**Parametri e flusso di esecuzione:**

- 33 - casella di controllo ID, 1 - abilita, 100 - pulsante ID. Lo stato della casella di controllo verrà incluso nella risposta solo per il pulsante Attiva.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpbutton-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-numgumpbutton-uonumgumpbuttongumpindex-value--uonumgumpbuttonanyany"></a>
#### `UO.NumGumpButton(gumpIndex, value)` — `UO.NumGumpButton(Any,Any)`

**Parametri:** `gumpIndex` (Any), `value` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-3#helper-3eee58472c3d56a3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](IT-Runtime-Helpers-B#helper-b514c45414447071): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpcheckbox"></a>

[Українська](UO-Commands-23#entry-api-uo-numgumpcheckbox) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpcheckbox) · [English](EN-UO-Commands-18#entry-api-uo-numgumpcheckbox) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumpcheckbox) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpcheckbox) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpcheckbox) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpcheckbox) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumpcheckbox) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpcheckbox) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpcheckbox)

<a name="entry-api-uo-numgumpcheckbox-uonumgumpcheckbox"></a>
## UO.NumGumpCheckBox

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-numgumpcheckbox-firme-c"></a>
### Firme C

```csharp
int UO.NumGumpCheckBox(object? gumpIndex, object? cbid, object? value);
```

Imposta lo stato del flag nel server gump per indice.

<a name="entry-api-uo-numgumpcheckbox-parametri"></a>
### Parametri

- `gumpIndex` — Obbligatorio int — indice del server attivo gump, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; controlla GetGumpID/GetGumpSerial prima di agire.
- `cbid` - int - l'esatto elemento ID dalla descrizione del gump. Questo non è il numero di serie dell'elemento; la ID mancante non viene sostituita con un indice.
- `value` — int — 1 abilita/seleziona, 0 disabilita. Vengono riconosciuti anche i valori numerici diversi da zero, true e check. Si consigliano 0 e 1.

<a name="entry-api-uo-numgumpcheckbox-valore-restituito"></a>
### Valore restituito

int (bool) — 1, se l'elemento richiesto viene trovato e il suo valore finale corrisponde a quello specificato; 0 se l'indice non è valido, manca il tipo ID/elemento, oppure se il campo non ha assunto un valore esatto. Anche la reimpostazione di un valore già impostato ha esito positivo.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-numgumpcheckbox-comportamento"></a>
### Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Cambia lo stato locale. I campi e i pulsanti di opzione selezionati vengono inviati seguiti dalla risposta del pulsante.
- La selezione di un pulsante di opzione deseleziona il pulsante di opzione adiacente dello stesso gruppo; le caselle di controllo regolari sono indipendenti.

<a name="entry-api-uo-numgumpcheckbox-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-numgumpcheckbox-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.NumGumpCheckBox(0, 33, 1);
UO.Print("NumGumpCheckBox: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpcheckbox-1-imposta-il-valore-e-controlla-il-risultato-script-diretto"></a>
#### 1. Imposta il valore e controlla il risultato: script diretto

**Parametri e flusso di esecuzione:**

- 0 — indice della finestra; 33 — esatto CBID; 1 - nuovo valore. Sostituisci 33 con ID del tuo gump.

```csharp
var ok = UO.NumGumpCheckBox(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpcheckbox-2-cancella-valore---funzione-script"></a>
#### 2. Cancella valore - Funzione script

**Parametri e flusso di esecuzione:**

- 0 cancella il campo o lo deseleziona. Viene restituito l'esito positivo della modifica, non il nuovo valore del campo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpCheckBox(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumpcheckbox-3-compila-prima-di-rispondere---classe-di-script"></a>
#### 3. Compila prima di rispondere - Classe di script

**Parametri e flusso di esecuzione:**

- 100 - esempio di conferma ButtonID del server; deve essere sostituito ID della tua finestra. Da 0 a SendGumpSelect(0,100) è l'indice della finestra.
- La risposta può chiudere il gump e cambiare gli indici. inviato significa invio locale, risultato di un'operazione non confermata dal server.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpcheckbox-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-numgumpcheckbox-uonumgumpcheckboxgumpindex-cbid-value--uonumgumpcheckboxanyanyany"></a>
#### `UO.NumGumpCheckBox(gumpIndex, cbid, value)` — `UO.NumGumpCheckBox(Any,Any,Any)`

**Parametri:** `gumpIndex` (Any), `cbid` (Any), `value` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-7#helper-7784e001c8ba1ba0).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](IT-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpradiobutton"></a>

[Українська](UO-Commands-24#entry-api-uo-numgumpradiobutton) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpradiobutton) · [English](EN-UO-Commands-18#entry-api-uo-numgumpradiobutton) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumpradiobutton) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpradiobutton) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpradiobutton) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpradiobutton) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumpradiobutton) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpradiobutton) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpradiobutton)

<a name="entry-api-uo-numgumpradiobutton-uonumgumpradiobutton"></a>
## UO.NumGumpRadiobutton

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-numgumpradiobutton-firme-c"></a>
### Firme C

```csharp
int UO.NumGumpRadiobutton(object? gumpIndex, object? radiobuttonID, object? value);
```

Imposta lo stato di un pulsante di opzione in un server gump per indice.

<a name="entry-api-uo-numgumpradiobutton-parametri"></a>
### Parametri

- `gumpIndex` — Obbligatorio int — indice del server attivo gump, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; controlla GetGumpID/GetGumpSerial prima di agire.
- `radiobuttonID` - int - l'esatto elemento ID dalla descrizione del gump. Questo non è il numero di serie dell'elemento; la ID mancante non viene sostituita con un indice.
- `value` — int — 1 abilita/seleziona, 0 disabilita. Vengono riconosciuti anche i valori numerici diversi da zero, true e check. Si consigliano 0 e 1.

<a name="entry-api-uo-numgumpradiobutton-valore-restituito"></a>
### Valore restituito

int (bool) — 1, se l'elemento richiesto viene trovato e il suo valore finale corrisponde a quello specificato; 0 se l'indice non è valido, manca il tipo ID/elemento, oppure se il campo non ha assunto un valore esatto. Anche la reimpostazione di un valore già impostato ha esito positivo.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-numgumpradiobutton-comportamento"></a>
### Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Cambia lo stato locale. I campi e i pulsanti di opzione selezionati vengono inviati seguiti dalla risposta del pulsante.
- La selezione di un pulsante di opzione deseleziona il pulsante di opzione adiacente dello stesso gruppo; le caselle di controllo regolari sono indipendenti.

<a name="entry-api-uo-numgumpradiobutton-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-numgumpradiobutton-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.NumGumpRadiobutton(0, 33, 1);
UO.Print("NumGumpRadiobutton: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpradiobutton-1-imposta-il-valore-e-controlla-il-risultato-script-diretto"></a>
#### 1. Imposta il valore e controlla il risultato: script diretto

**Parametri e flusso di esecuzione:**

- 0 — indice della finestra; 33 — RadiobuttonID esatto; 1 - nuovo valore. Sostituisci 33 con ID del tuo gump.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpradiobutton-2-cancella-valore---funzione-script"></a>
#### 2. Cancella valore - Funzione script

**Parametri e flusso di esecuzione:**

- 0 cancella il campo o lo deseleziona. Viene restituito l'esito positivo della modifica, non il nuovo valore del campo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumpradiobutton-3-compila-prima-di-rispondere---classe-di-script"></a>
#### 3. Compila prima di rispondere - Classe di script

**Parametri e flusso di esecuzione:**

- 100 - esempio di conferma ButtonID del server; deve essere sostituito ID della tua finestra. Da 0 a SendGumpSelect(0,100) è l'indice della finestra.
- La risposta può chiudere il gump e cambiare gli indici. inviato significa invio locale, risultato di un'operazione non confermata dal server.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpradiobutton-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-numgumpradiobutton-uonumgumpradiobuttongumpindex-radiobuttonid-value--uonumgumpradiobuttonanyanyany"></a>
#### `UO.NumGumpRadiobutton(gumpIndex, radiobuttonID, value)` — `UO.NumGumpRadiobutton(Any,Any,Any)`

**Parametri:** `gumpIndex` (Any), `radiobuttonID` (Any), `value` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-f7b8d2ff632f4086).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](IT-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumptextentry"></a>

[Українська](UO-Commands-24#entry-api-uo-numgumptextentry) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumptextentry) · [English](EN-UO-Commands-18#entry-api-uo-numgumptextentry) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumptextentry) · [Français](FR-UO-Commands-20#entry-api-uo-numgumptextentry) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumptextentry) · [Español](ES-UO-Commands-19#entry-api-uo-numgumptextentry) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumptextentry) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumptextentry) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumptextentry)

<a name="entry-api-uo-numgumptextentry-uonumgumptextentry"></a>
## UO.NumGumpTextEntry

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-numgumptextentry-firme-c"></a>
### Firme C

```csharp
int UO.NumGumpTextEntry(object? gumpIndex, object? textEntryID, object? value);
```

Imposta il testo del campo di input nel server gump per indice.

<a name="entry-api-uo-numgumptextentry-parametri"></a>
### Parametri

- `gumpIndex` — Obbligatorio int — indice del server attivo gump, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; controlla GetGumpID/GetGumpSerial prima di agire.
- `textEntryID` - int - l'esatto elemento ID dalla descrizione del gump. Questo non è il numero di serie dell'elemento; la ID mancante non viene sostituita con un indice.
- `value` - string - nuovo testo. Una stringa vuota cancella il campo; le restrizioni di lunghezza/carattere sul campo stesso vengono mantenute.

<a name="entry-api-uo-numgumptextentry-valore-restituito"></a>
### Valore restituito

int (bool) — 1, se l'elemento richiesto viene trovato e il suo valore finale corrisponde a quello specificato; 0 se l'indice non è valido, manca il tipo ID/elemento, oppure se il campo non ha assunto un valore esatto. Anche la reimpostazione di un valore già impostato ha esito positivo.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-numgumptextentry-comportamento"></a>
### Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Cambia lo stato locale. I campi e i pulsanti di opzione selezionati vengono inviati seguiti dalla risposta del pulsante.
- La selezione di un pulsante di opzione deseleziona il pulsante di opzione adiacente dello stesso gruppo; le caselle di controllo regolari sono indipendenti.

<a name="entry-api-uo-numgumptextentry-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-numgumptextentry-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.NumGumpTextEntry(0, 33, "500");
UO.Print("NumGumpTextEntry: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumptextentry-1-imposta-il-valore-e-controlla-il-risultato-script-diretto"></a>
#### 1. Imposta il valore e controlla il risultato: script diretto

**Parametri e flusso di esecuzione:**

- 0 — indice della finestra; 33 — esatto TextEntryID; '500' è il nuovo valore. Sostituisci 33 con ID del tuo gump.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumptextentry-2-cancella-valore---funzione-script"></a>
#### 2. Cancella valore - Funzione script

**Parametri e flusso di esecuzione:**

- '' cancella il campo o lo deseleziona. Viene restituito l'esito positivo della modifica, non il nuovo valore del campo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumptextentry-3-compila-prima-di-rispondere---classe-di-script"></a>
#### 3. Compila prima di rispondere - Classe di script

**Parametri e flusso di esecuzione:**

- 100 - esempio di conferma ButtonID del server; deve essere sostituito ID della tua finestra. Da 0 a SendGumpSelect(0,100) è l'indice della finestra.
- La risposta può chiudere il gump e cambiare gli indici. inviato significa invio locale, risultato di un'operazione non confermata dal server.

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
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumptextentry-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-numgumptextentry-uonumgumptextentrygumpindex-textentryid-value--uonumgumptextentryanyanyany"></a>
#### `UO.NumGumpTextEntry(gumpIndex, textEntryID, value)` — `UO.NumGumpTextEntry(Any,Any,Any)`

**Parametri:** `gumpIndex` (Any), `textEntryID` (Any), `value` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-52edb019b57501d2).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](IT-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-objatlayer"></a>

[Українська](UO-Commands-24#entry-api-uo-objatlayer) · [Русский](RU-UO-Commands-24#entry-api-uo-objatlayer) · [English](EN-UO-Commands-18#entry-api-uo-objatlayer) · [Deutsch](DE-UO-Commands-20#entry-api-uo-objatlayer) · [Français](FR-UO-Commands-20#entry-api-uo-objatlayer) · [Italiano](IT-UO-Commands-19#entry-api-uo-objatlayer) · [Español](ES-UO-Commands-19#entry-api-uo-objatlayer) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-objatlayer) · [日本語](JA-UO-Commands-21#entry-api-uo-objatlayer) · [한국어](KO-UO-Commands-20#entry-api-uo-objatlayer)

<a name="entry-api-uo-objatlayer-uoobjatlayer"></a>
## UO.ObjAtLayer

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-objatlayer-firme-c"></a>
### Firme C

```csharp
dynamic UO.ObjAtLayer(object? layer);
```

Trova un oggetto nel livello specificato dell'equipaggiamento del tuo personaggio.

<a name="entry-api-uo-objatlayer-parametri"></a>
### Parametri

- `layer` — Un argomento obbligatorio: numero di livello 1..29 o un nome di stringa dall'elenco seguente. Il numero 0 e il nome Invalid danno 0. Le maiuscole e gli spazi finali del nome vengono ignorati. Un nome di stringa sconosciuto causa un errore di script; la stringa numerica "1" non sostituisce il numero 1.

<a name="entry-api-uo-objatlayer-valore-restituito"></a>
### Valore restituito

Il formato numerico restituisce int - serial per l'elemento o 0 per un livello vuoto/non valido. La forma stringa restituisce string nella forma "0x40001001" se l'elemento viene trovato, altrimenti int 0. Questo è il ID dell'articolo, non il numero del livello, graphic/type o la quantità. Metadati object? il formato stringa riflette due possibili tipi di risultato.

<a name="entry-api-uo-objatlayer-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- I dati dell'apparecchiatura self vengono controllati. Il team non apre la borsa, non indossa l'oggetto né invia una richiesta di ispezione.
- I numeri esterni a 1..29 danno 0 senza conversione modulo 256; ad esempio, 257 non può selezionare la mano destra.
- Tutti i livelli numerici e i nomi di stringa supportati:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

<a name="entry-api-uo-objatlayer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-objatlayer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial) UO.Print("Equipped serial: " + serial);
else UO.Print("The layer is empty");
```

<a name="entry-api-uo-objatlayer-1-elemento-a-destra-per-nome-del-livello-script-diretto"></a>
#### 1. Elemento a destra per nome del livello: script diretto

**Parametri e flusso di esecuzione:**

- La mano destra seleziona il livello 1. In caso di successo, la mano è una stringa esadecimale; se assente, il numero 0.
- Convert.ToString consente di visualizzare entrambi i tipi possibili. Il risultato non può essere preso come graphic dell'arma.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayer-2-livello-numerico-e-proprietà-delloggetto---funzione-dello-script"></a>
#### 2. Livello numerico e proprietà dell'oggetto - funzione dello script

**Parametri e flusso di esecuzione:**

- Il numero 2 seleziona TwoHanded. Questo modulo restituisce sempre int.
- Exists verifica che l'oggetto sia disponibile per la lettura delle sue proprietà. GetGraphic restituisce un type separato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayer-3-prendi-lo-zaino-e-verifica-la-presenza-di-livelli-non-validi---classe-di-script"></a>
#### 3. Prendi lo zaino e verifica la presenza di livelli non validi - classe di script

**Parametri e flusso di esecuzione:**

- 21—strato Backpack; risultato 0 è possibile prima di caricare l'attrezzatura.
- 257 è fuori dall'elenco e dà sempre 0. Questa non è una designazione alternativa per lo strato 1.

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-objatlayer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-objatlayer-uoobjatlayerlayer--uoobjatlayerany"></a>
#### `UO.ObjAtLayer(layer)` — `UO.ObjAtLayer(Any)`

**Parametri:** `layer` (Any/String)

**Risultato:** `dynamic` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-2#helper-28339a76fe87e261).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(ObjAtLayer(Text(0)))`.
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](IT-Runtime-Helpers-E#helper-e3833f35f4752c8a): `ObjAtLayer(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](IT-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "objatlayer":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String

                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

<a name="entry-api-uo-objatlayer-uoobjatlayerlayer--uoobjatlayerstring"></a>
#### `UO.ObjAtLayer(layer)` — `UO.ObjAtLayer(String)`

**Parametri:** `layer` (Any/String)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](IT-Runtime-Helpers-E#helper-e3833f35f4752c8a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](IT-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](IT-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue ObjAtLayer(string layer)

        {

            var id = bridge.ObjAtLayer(ConvertLayer(layer));

            if (id == 0)

                return InjectionValue.Zero;



            return new InjectionValue("0x" + id.ToString("X8"));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-objatlayerex"></a>

[Українська](UO-Commands-24#entry-api-uo-objatlayerex) · [Русский](RU-UO-Commands-24#entry-api-uo-objatlayerex) · [English](EN-UO-Commands-18#entry-api-uo-objatlayerex) · [Deutsch](DE-UO-Commands-20#entry-api-uo-objatlayerex) · [Français](FR-UO-Commands-20#entry-api-uo-objatlayerex) · [Italiano](IT-UO-Commands-19#entry-api-uo-objatlayerex) · [Español](ES-UO-Commands-20#entry-api-uo-objatlayerex) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex) · [日本語](JA-UO-Commands-21#entry-api-uo-objatlayerex) · [한국어](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-objatlayerex-uoobjatlayerex"></a>
## UO.ObjAtLayerEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-objatlayerex-firme-c"></a>
### Firme C

```csharp
int UO.ObjAtLayerEx(object? layerType, object? playerID);
```

Legge un elemento/contenitore nel livello specificato per il carattere caricato specificato.

<a name="entry-api-uo-objatlayerex-parametri"></a>
### Parametri

- `layerType` — Numero numerico del livello 1..29. Accetta un numero intero o una stringa numerica, come 26 o "0x1A". I nomi delle stringhe Rhand/ShopBuyRestock e le costanti del layer nudo non vengono convertiti in numeri qui. Usa un numero.
- `playerID`: carattere seriale/mobile, un numero, una stringa esadecimale o un nome di oggetto risolvibile, come "self"/"lasttarget". Il grafico/type dell'articolo o ID del contenitore stesso non sono adatti.

<a name="entry-api-uo-objatlayerex-valore-restituito"></a>
### Valore restituito

int: serial dell'oggetto/contenitore sul livello o 0 se il livello è vuoto/sconosciuto, il numero non è valido o non è caricato alcun cellulare. Questo non è bool o un numero di livello.

<a name="entry-api-uo-objatlayerex-comportamento"></a>
### Comportamento

- La lettura è locale, senza target, acquisto, apertura di contenitore e richiesta di rete.
- L'intervallo 1..29 è controllato. La conversione di un parametro stringa inappropriato può causare un errore; Non è necessario passare un nome di livello arbitrario al posto di un numero.
- È disponibile un UO.ObjAtLayer separato per un carattere personalizzato con un nome di livello stringa. Non confondere il livello con world Z, l'indice statico o la coordinata gump.

<a name="entry-api-uo-objatlayerex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-objatlayerex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.ObjAtLayerEx(26, UO.GetSerial("lasttarget"));
UO.Print("ObjAtLayerEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-objatlayerex-1-ricevi-un-contenitore-del-negozio-ed-elenca-i-prodotti---script-diretto"></a>
#### 1. Ricevi un contenitore del negozio ed elenca i prodotti - script diretto

**Parametri e flusso di esecuzione:**

- LayerType=26; ID giocatore=venditore; negozio — contenitore serial. Per GetContent viene passato il negozio, non il numero del livello.
- L'array è indicizzato da 0 alla lunghezza meno 1. Ogni elemento è serial. Un array vuoto significa che non ci sono elementi immediati caricati; l'acquisto non è stato portato a termine.

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayerex-2-seleziona-la-merce-del-graphic-desiderato-e-conta-le-unità---funzione-script"></a>
#### 2. Seleziona la merce del graphic desiderato e conta le unità - funzione script

**Parametri e flusso di esecuzione:**

- wantedType è graphic e l'elemento è ID di un singolo articolo. stack conta record/stack; unità aggiunge il numero in essi contenuto.
- Si tratta della lettura della quantità già ricevuta, non del saldo garantito da un futuro acquisto. Non c'è nessun prezzo specificato qui.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayerex-3-confronta-tre-livelli-del-negozio-attraverso-la-procedura-completa-classe-di-script"></a>
#### 3. Confronta tre livelli del negozio attraverso la procedura completa: classe di script

**Parametri e flusso di esecuzione:**

- ShowVendorLayer è dichiarato nella sua interezza. fornitore - ID NPC, layerNumber - 26/27/28, didascalia - solo firma.
- I contenitori potrebbero essere sconosciuti al client. 0 viene controllato prima di GetContent: un GetContent(0) esplicito significherebbe chiedere oggetti a terra, cosa che qui non è richiesta.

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-objatlayerex-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-objatlayerex-uoobjatlayerexlayertype-playerid--uoobjatlayerexanyany"></a>
#### `UO.ObjAtLayerEx(layerType, playerID)` — `UO.ObjAtLayerEx(Any,Any)`

**Parametri:** `layerType` (Any), `playerID` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-7#helper-7a35ccd56cf11be0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](IT-Runtime-Helpers-4#helper-4c0cced5e4e97076): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "objatlayerex": return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-obstaclelookahead"></a>

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead"></a>
<a name="entry-api-uo-obstaclelookahead-uoobstaclelookahead"></a>
## UO.ObstacleLookAhead

[Implementazione del punto di ingresso](IT-Runtime-Entry-Points#entry-uo-obstaclelookahead)

[Українська](UO-Topic-gameplay-settings#uo-obstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead)

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-signatures"></a>
<a name="entry-api-uo-obstaclelookahead-firme-c"></a>
### Firme C

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-purpose"></a>
<a name="entry-api-uo-obstaclelookahead-scopo"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — controllo anticipato del percorso.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-parameters"></a>
<a name="entry-api-uo-obstaclelookahead-parametri"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `int` | controllo anticipato del percorso. caselle del mondo. Il valore è limitato a 0…5. |

Nessun parametro. → getter.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-returns"></a>
<a name="entry-api-uo-obstaclelookahead-valore-restituito"></a>
### Valore restituito

`int` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `3`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-ownership"></a>
<a name="entry-api-uo-obstaclelookahead-ambito"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-behavior"></a>
<a name="entry-api-uo-obstaclelookahead-comportamento-reale"></a>
### Comportamento reale

I comandi Step usano il pianificatore locale e limitato di aggiramento. La ricerca avanza in piccoli intervalli; budget 0 esclude i percorsi alternativi. La casella successiva viene controllata anche con anticipo 0. I percorsi MoveTo hanno parametri espliciti propri.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-examples"></a>
<a name="entry-api-uo-obstaclelookahead-esempi-autonomi"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-chat"></a>
<a name="entry-api-uo-obstaclelookahead-nella-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-related"></a>
<a name="entry-api-uo-obstaclelookahead-comandi-correlati"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleScanDistance](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance)


<a name="entry-api-uo-obstaclescandistance"></a>

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance"></a>
<a name="entry-api-uo-obstaclescandistance-uoobstaclescandistance"></a>
## UO.ObstacleScanDistance

[Implementazione del punto di ingresso](IT-Runtime-Entry-Points#entry-uo-obstaclescandistance)

[Українська](UO-Topic-gameplay-settings#uo-obstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance)

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-signatures"></a>
<a name="entry-api-uo-obstaclescandistance-firme-c"></a>
### Firme C

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-purpose"></a>
<a name="entry-api-uo-obstaclescandistance-scopo"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — budget laterale di aggiramento.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-parameters"></a>
<a name="entry-api-uo-obstaclescandistance-parametri"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `int` | budget laterale di aggiramento. caselle del mondo. Il valore è limitato a 0…5. |

Nessun parametro. → getter.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-returns"></a>
<a name="entry-api-uo-obstaclescandistance-valore-restituito"></a>
### Valore restituito

`int` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `2`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-ownership"></a>
<a name="entry-api-uo-obstaclescandistance-ambito"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-behavior"></a>
<a name="entry-api-uo-obstaclescandistance-comportamento-reale"></a>
### Comportamento reale

I comandi Step usano il pianificatore locale e limitato di aggiramento. La ricerca avanza in piccoli intervalli; budget 0 esclude i percorsi alternativi. La casella successiva viene controllata anche con anticipo 0. I percorsi MoveTo hanno parametri espliciti propri.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-examples"></a>
<a name="entry-api-uo-obstaclescandistance-esempi-autonomi"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-chat"></a>
<a name="entry-api-uo-obstaclescandistance-nella-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-related"></a>
<a name="entry-api-uo-obstaclescandistance-comandi-correlati"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleLookAhead](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead)



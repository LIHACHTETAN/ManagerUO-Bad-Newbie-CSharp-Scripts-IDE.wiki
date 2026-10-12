[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Conversione e compatibilità

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Converte numeri, serial e formati di script legacy. Un nome compatibile può avere restrizioni o un'operazione esplicitamente vietata: questo è indicato sulla carta.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Hex / int | [UO.Hex2Int](IT-UO-Topic-conversion-compatibility#uo-hex2int) · [UO.Int2Hex](IT-UO-Topic-conversion-compatibility#uo-int2hex) |
| EUO ↔ Injection | [UO.EUO2ID](IT-UO-Topic-conversion-compatibility#uo-euo2id) · [UO.EUO2Type](IT-UO-Topic-conversion-compatibility#uo-euo2type) · [UO.EUO2Inj](IT-UO-Topic-conversion-compatibility#uo-euo2inj) · [UO.Inj2EUO](IT-UO-Topic-conversion-compatibility#uo-inj2euo) |
| EasyUO | [UO.GetEasyUO](IT-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](IT-UO-Topic-profiles-configuration#uo-seteasyuo) |
| Conversione di tipo | [C# e libreria standard](IT-CSharp-Language-Manual) [C# e libreria standard](IT-CSharp-Language-Manual) [C# e libreria standard](IT-CSharp-Language-Manual) [C# e libreria standard](IT-CSharp-Language-Manual) [C# e libreria standard](IT-CSharp-Language-Manual) · [C# e libreria standard](IT-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Conversione

[UO.Hex2Int](IT-UO-Topic-conversion-compatibility#uo-hex2int) · [UO.Int2Hex](IT-UO-Topic-conversion-compatibility#uo-int2hex) · [UO.ScanInt](IT-UO-Topic-conversion-compatibility#uo-scanint) · [UO.EUO2ID](IT-UO-Topic-conversion-compatibility#uo-euo2id) · [UO.EUO2Inj](IT-UO-Topic-conversion-compatibility#uo-euo2inj) · [UO.EUO2Type](IT-UO-Topic-conversion-compatibility#uo-euo2type) · [UO.Inj2EUO](IT-UO-Topic-conversion-compatibility#uo-inj2euo)

### Limiti di compatibilità

[UO.BoxHack](IT-UO-Topic-conversion-compatibility#uo-boxhack) · [UO.ShutdownWindows](IT-UO-Topic-conversion-compatibility#uo-shutdownwindows)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.Int2Hex

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-conversion-compatibility#uo-int2hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-conversion-compatibility#uo-euo2id)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

## Riferimento completo dei comandi

---

<a name="uo-boxhack"></a>
## UO.BoxHack

[Українська](UO-Topic-conversion-compatibility#uo-boxhack) · [Русский](RU-UO-Topic-conversion-compatibility#uo-boxhack) · [English](EN-UO-Topic-conversion-compatibility#uo-boxhack) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-boxhack) · [Français](FR-UO-Topic-conversion-compatibility#uo-boxhack) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-boxhack) · [Español](ES-UO-Topic-conversion-compatibility#uo-boxhack) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-boxhack) · [日本語](JA-UO-Topic-conversion-compatibility#uo-boxhack) · [한국어](KO-UO-Topic-conversion-compatibility#uo-boxhack)

<a name="uo-boxhack-firme-c"></a>
### Firme C#

```csharp
void UO.BoxHack();
```

Stampa un avviso che la patch del client nativo legacy BoxHack non è richiesta da ClassicUO.

<a name="uo-boxhack-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-boxhack-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-boxhack-comportamento"></a>
### Comportamento

- Il ramo ExecuteLegacyManualAlias chiama solo SystemMessage. Non corregge il movimento, la voce, i contenitori o il protocollo di rete.

<a name="uo-boxhack-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-boxhack-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.BoxHack");
UO.BoxHack();
```

<a name="uo-boxhack-1-avviso-di-compatibilità---script-diretto"></a>
#### 1. Avviso di compatibilità - Script diretto

**Parametri e flusso di esecuzione:**

- Il messaggio descrive la mancata necessità della vecchia patch.

```csharp
UO.BoxHack();
```

<a name="uo-boxhack-2-procedura-di-chiamata---funzione-script"></a>
#### 2. Procedura di chiamata - funzione script

**Parametri e flusso di esecuzione:**

- La procedura di compatibilità non modifica il mondo di gioco.

```csharp
return  RunScenario();
 object? RunScenario()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.BoxHack();
}
```

<a name="uo-boxhack-3-continuazione-dello-script---classe-di-script"></a>
#### 3. Continuazione dello script - Classe di script

**Parametri e flusso di esecuzione:**

- Dopo il messaggio diagnostico, l'esecuzione continua.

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
        UO.BoxHack();
        UO.Print("continued");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-boxhack-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-boxhack-uoboxhack--uoboxhack"></a>
#### `UO.BoxHack()` — `UO.BoxHack()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-4#helper-42d052e9ec1072e3).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2id"></a>
## UO.EUO2ID

[Українська](UO-Topic-conversion-compatibility#uo-euo2id) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2id) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2id) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2id) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2id) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2id) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2id) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2id) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2id) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2id)

<a name="uo-euo2id-firme-c"></a>
### Firme C#

```csharp
dynamic UO.EUO2ID(object? euo);
```

Decodifica la notazione letterale EasyUO in radice 26 con A=0.

<a name="uo-euo2id-parametri"></a>
### Parametri

- `euo` — Stringa/valore EasyUO. Le lettere vengono convertite in maiuscolo; i caratteri non alfabetici vengono saltati.

<a name="uo-euo2id-valore-restituito"></a>
### Valore restituito

int — il valore numerico risultante a 32 bit; questa non è una stringa esadecimale.

<a name="uo-euo2id-comportamento"></a>
### Comportamento

- Calcola in sequenza valore=valore*26+(lettera-A). L'accumulatore uint viene eseguito senza controllo, quindi l'overflow avvolge i bit 32. La stringa vuota e la stringa senza lettere danno 0. Non cerca nessun oggetto nel mondo.

<a name="uo-euo2id-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-euo2id-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.EUO2ID("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-euo2id-1-valore-a-lettera-singola-script-diretto"></a>
#### 1. Valore a lettera singola: script diretto

**Parametri e flusso di esecuzione:**

- B codifica il numero 1.

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2id-2-caratteri-diversi-dalle-lettere-funzione-dello-script"></a>
#### 2. Caratteri diversi dalle lettere: funzione dello script

**Parametri e flusso di esecuzione:**

- Il caso non è importante; Il trattino e il punto esclamativo vengono saltati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2ID("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2id-3-voce-nulla-classe-di-script"></a>
#### 3. Voce nulla: classe di script

**Parametri e flusso di esecuzione:**

- A codifica zero; il risultato non indica l'oggetto trovato.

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
        var value = UO.EUO2ID("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2id-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-euo2id-uoeuo2ideuo--uoeuo2idany"></a>
#### `UO.EUO2ID(euo)` — `UO.EUO2ID(Any)`

**Parametri:** `euo` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-B#helper-b32bf6513d81c2d9).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](IT-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2inj"></a>
## UO.EUO2Inj

[Українська](UO-Topic-conversion-compatibility#uo-euo2inj) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2inj) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2inj) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2inj) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2inj) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2inj) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2inj) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2inj) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2inj) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2inj)

<a name="uo-euo2inj-firme-c"></a>
### Firme C#

```csharp
string UO.EUO2Inj(object? easyValue);
```

Decodifica la notazione letterale EasyUO in radice 26 con A=0.

<a name="uo-euo2inj-parametri"></a>
### Parametri

- `easyValue` — Stringa/valore EasyUO. Le lettere vengono convertite in maiuscolo; i caratteri non alfabetici vengono saltati.

<a name="uo-euo2inj-valore-restituito"></a>
### Valore restituito

string è la stringa esadecimale dell'Iniezione del risultante serial.

<a name="uo-euo2inj-comportamento"></a>
### Comportamento

- Calcola in sequenza valore=valore*26+(lettera-A). L'accumulatore uint viene eseguito senza controllo, quindi l'overflow avvolge i bit 32. La stringa vuota e la stringa senza lettere danno 0. Non cerca nessun oggetto nel mondo.

<a name="uo-euo2inj-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-euo2inj-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.EUO2Inj("B");
UO.Print("EUO2Inj: " + Convert.ToString(result));
```

<a name="uo-euo2inj-1-valore-a-lettera-singola-script-diretto"></a>
#### 1. Valore a lettera singola: script diretto

**Parametri e flusso di esecuzione:**

- B codifica il numero 1.

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2inj-2-caratteri-diversi-dalle-lettere-funzione-dello-script"></a>
#### 2. Caratteri diversi dalle lettere: funzione dello script

**Parametri e flusso di esecuzione:**

- Il caso non è importante; Il trattino e il punto esclamativo vengono saltati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2inj-3-voce-nulla-classe-di-script"></a>
#### 3. Voce nulla: classe di script

**Parametri e flusso di esecuzione:**

- A codifica zero; il risultato non indica l'oggetto trovato.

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2inj-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-euo2inj-uoeuo2injeasyvalue--uoeuo2injany"></a>
#### `UO.EUO2Inj(easyValue)` — `UO.EUO2Inj(Any)`

**Parametri:** `easyValue` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.EUO2Inj`](IT-Runtime-Helpers-7#helper-799f5b754d15a611).
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string EUO2Inj(InjectionValue easyValue)

        {

            uint value = 0;

            foreach (char c in easyValue.ToString().ToUpperInvariant())

            {

                if (c < 'A' || c > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(c - 'A'));

            }

            return NumberConversions.ToHex(unchecked((int)value));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2type"></a>
## UO.EUO2Type

[Українська](UO-Topic-conversion-compatibility#uo-euo2type) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2type) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2type) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2type) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2type) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2type) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2type) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2type) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2type) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2type)

<a name="uo-euo2type-firme-c"></a>
### Firme C#

```csharp
dynamic UO.EUO2Type(object? euo);
```

Decodifica la notazione letterale EasyUO in radice 26 con A=0.

<a name="uo-euo2type-parametri"></a>
### Parametri

- `euo` — Stringa/valore EasyUO. Le lettere vengono convertite in maiuscolo; i caratteri non alfabetici vengono saltati.

<a name="uo-euo2type-valore-restituito"></a>
### Valore restituito

int — il valore numerico risultante a 32 bit; questa non è una stringa esadecimale.

<a name="uo-euo2type-comportamento"></a>
### Comportamento

- Calcola in sequenza valore=valore*26+(lettera-A). L'accumulatore uint viene eseguito senza controllo, quindi l'overflow avvolge i bit 32. La stringa vuota e la stringa senza lettere danno 0. Non cerca nessun oggetto nel mondo.

<a name="uo-euo2type-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-euo2type-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-euo2type-1-valore-a-lettera-singola-script-diretto"></a>
#### 1. Valore a lettera singola: script diretto

**Parametri e flusso di esecuzione:**

- B codifica il numero 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2type-2-caratteri-diversi-dalle-lettere-funzione-dello-script"></a>
#### 2. Caratteri diversi dalle lettere: funzione dello script

**Parametri e flusso di esecuzione:**

- Il caso non è importante; Il trattino e il punto esclamativo vengono saltati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2type-3-voce-nulla-classe-di-script"></a>
#### 3. Voce nulla: classe di script

**Parametri e flusso di esecuzione:**

- A codifica zero; il risultato non indica l'oggetto trovato.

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2type-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-euo2type-uoeuo2typeeuo--uoeuo2typeany"></a>
#### `UO.EUO2Type(euo)` — `UO.EUO2Type(Any)`

**Parametri:** `euo` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-C#helper-ce33b78a55472106).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](IT-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hex2int"></a>
## UO.Hex2Int

[Українська](UO-Topic-conversion-compatibility#uo-hex2int) · [Русский](RU-UO-Topic-conversion-compatibility#uo-hex2int) · [English](EN-UO-Topic-conversion-compatibility#uo-hex2int) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-hex2int) · [Français](FR-UO-Topic-conversion-compatibility#uo-hex2int) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-hex2int) · [Español](ES-UO-Topic-conversion-compatibility#uo-hex2int) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-hex2int) · [日本語](JA-UO-Topic-conversion-compatibility#uo-hex2int) · [한국어](KO-UO-Topic-conversion-compatibility#uo-hex2int)

<a name="uo-hex2int-firme-c"></a>
### Firme C#

```csharp
int UO.Hex2Int(object? value);
```

Converte un valore numerico o un testo numerico in un int.

<a name="uo-hex2int-parametri"></a>
### Parametri

- `value` — Testo int, double, double o testo esadecimale con 0x. Sono ammessi spazi attorno ai bordi e al cartello. Le stringhe alias "self"/"lasttarget" non sono consentite qui.

<a name="uo-hex2int-valore-restituito"></a>
### Valore restituito

int con 32 bit; esadecimale 0xFFFFFFFF dà -1. double viene troncato a zero con un controllo dell'intervallo. Array e null in NumberConversions.ToInt danno come risultato 0.

<a name="uo-hex2int-comportamento"></a>
### Comportamento

- Nonostante il nome, è accettato il testo decimale. Il testo non valido dà FormatException, il tipo non supportato dà InvalidCastException; overflow double: errore di conversione.
- La formattazione inversa è UO.Int2Hex. Una trasformazione non prova l'esistenza di un oggetto.

<a name="uo-hex2int-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-hex2int-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Hex2Int("0x40001234");
UO.Print("Hex2Int: " + Convert.ToString(result));
```

<a name="uo-hex2int-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Converte un valore numerico o un testo numerico in un int.

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

<a name="uo-hex2int-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Nonostante il nome, è accettato il testo decimale. Il testo non valido dà FormatException, il tipo non supportato dà InvalidCastException; overflow double: errore di conversione.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

<a name="uo-hex2int-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La formattazione inversa è UO.Int2Hex. Una trasformazione non prova l'esistenza di un oggetto.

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
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-hex2int-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-hex2int-uohex2intvalue--uohex2intany"></a>
#### `UO.Hex2Int(value)` — `UO.Hex2Int(Any)`

**Parametri:** `value` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Hex2Int`](IT-Runtime-Helpers-A#helper-a02791b3a003926a).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Hex2Int(InjectionValue value) => NumberConversions.ToInt(value);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-inj2euo"></a>
## UO.Inj2EUO

[Українська](UO-Topic-conversion-compatibility#uo-inj2euo) · [Русский](RU-UO-Topic-conversion-compatibility#uo-inj2euo) · [English](EN-UO-Topic-conversion-compatibility#uo-inj2euo) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-inj2euo) · [Français](FR-UO-Topic-conversion-compatibility#uo-inj2euo) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-inj2euo) · [Español](ES-UO-Topic-conversion-compatibility#uo-inj2euo) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-inj2euo) · [日本語](JA-UO-Topic-conversion-compatibility#uo-inj2euo) · [한국어](KO-UO-Topic-conversion-compatibility#uo-inj2euo)

<a name="uo-inj2euo-firme-c"></a>
### Firme C#

```csharp
string UO.Inj2EUO(object? serialValue);
```

Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.

<a name="uo-inj2euo-parametri"></a>
### Parametri

- `serialValue` — Numero fino a NumberConversions.ToInt, quindi uint senza segno con bit conservati. Per un alias, prendi prima GetSerial/Hex2Int.

<a name="uo-inj2euo-valore-restituito"></a>
### Valore restituito

string sono le solite cifre di base 26 con A=0..Z=25. Zero dà "A". Questo non è un nome esadecimale o di oggetto.

<a name="uo-inj2euo-comportamento"></a>
### Comportamento

- L'algoritmo inserisce la lettera A + valore % 26 a sinistra e divide uint per 26 a zero. Questa è la conversione del progetto, non il numero di colonna di Excel A1.
- EUO2Inj esegue la conversione inversa in una stringa esadecimale. La codifica non crea un oggetto e non lo richiede al client.

<a name="uo-inj2euo-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-inj2euo-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Inj2EUO(0);
UO.Print("Inj2EUO: " + Convert.ToString(result));
```

<a name="uo-inj2euo-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

<a name="uo-inj2euo-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- L'algoritmo inserisce la lettera A + valore % 26 a sinistra e divide uint per 26 a zero. Questa è la conversione del progetto, non il numero di colonna di Excel A1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

<a name="uo-inj2euo-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- EUO2Inj esegue la conversione inversa in una stringa esadecimale. La codifica non crea un oggetto e non lo richiede al client.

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-inj2euo-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-inj2euo-uoinj2euoserialvalue--uoinj2euoany"></a>
#### `UO.Inj2EUO(serialValue)` — `UO.Inj2EUO(Any)`

**Parametri:** `serialValue` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Inj2EUO`](IT-Runtime-Helpers-7#helper-747d9022e3296b9e).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serialValue)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string Inj2EUO(InjectionValue serialValue)

        {

            uint value = unchecked((uint)NumberConversions.ToInt(serialValue));

            if (value == 0)

                return "A";

            var result = new StringBuilder();

            while (value > 0)

            {

                result.Insert(0, (char)('A' + value % 26));

                value /= 26;

            }

            return result.ToString();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-int2hex"></a>
## UO.Int2Hex

[Українська](UO-Topic-conversion-compatibility#uo-int2hex) · [Русский](RU-UO-Topic-conversion-compatibility#uo-int2hex) · [English](EN-UO-Topic-conversion-compatibility#uo-int2hex) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-int2hex) · [Français](FR-UO-Topic-conversion-compatibility#uo-int2hex) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-int2hex) · [Español](ES-UO-Topic-conversion-compatibility#uo-int2hex) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-int2hex) · [日本語](JA-UO-Topic-conversion-compatibility#uo-int2hex) · [한국어](KO-UO-Topic-conversion-compatibility#uo-int2hex)

<a name="uo-int2hex-firme-c"></a>
### Firme C#

```csharp
string UO.Int2Hex(object? value);
```

Formatta int come una stringa esadecimale serial.

<a name="uo-int2hex-parametri"></a>
### Parametri

- `value` - int o testo numerico/esadecimale; double viene troncato a zero con un controllo di overflow. Impossibile trovare l'alias dell'oggetto.

<a name="uo-int2hex-valore-restituito"></a>
### Valore restituito

string "0xXXXXXXXX": otto cifre esadecimali, tutti 32 bit int. Un valore negativo è rappresentato nel complemento a due.

<a name="uo-int2hex-comportamento"></a>
### Comportamento

- NumberConversions.ToInt esegue la conversione, quindi ToHex utilizza il formato X8. Ad esempio -1 restituisce "0xFFFFFFFF". Il testo numerico non valido causa un errore; questo non è un test per l'esistenza di serial.
- Per rappresentare un numero è sufficiente la conversione; la presenza dell'oggetto viene verificata da UO.Exists separatamente.

<a name="uo-int2hex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-int2hex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Int2Hex(1073746484);
UO.Print("Int2Hex: " + Convert.ToString(result));
```

<a name="uo-int2hex-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Formatta int come una stringa esadecimale serial.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

<a name="uo-int2hex-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- NumberConversions.ToInt esegue la conversione, quindi ToHex utilizza il formato X8. Ad esempio -1 restituisce "0xFFFFFFFF". Il testo numerico non valido causa un errore; questo non è un test per l'esistenza di serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

<a name="uo-int2hex-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Per rappresentare un numero è sufficiente la conversione; la presenza dell'oggetto viene verificata da UO.Exists separatamente.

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-int2hex-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-int2hex-uoint2hexvalue--uoint2hexany"></a>
#### `UO.Int2Hex(value)` — `UO.Int2Hex(Any)`

**Parametri:** `value` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Int2Hex`](IT-Runtime-Helpers-1#helper-19f8a4eace7437b6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(NumberConversions.ToInt(value))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-scanint"></a>
## UO.ScanInt

[Українська](UO-Topic-conversion-compatibility#uo-scanint) · [Русский](RU-UO-Topic-conversion-compatibility#uo-scanint) · [English](EN-UO-Topic-conversion-compatibility#uo-scanint) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-scanint) · [Français](FR-UO-Topic-conversion-compatibility#uo-scanint) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-scanint) · [Español](ES-UO-Topic-conversion-compatibility#uo-scanint) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-scanint) · [日本語](JA-UO-Topic-conversion-compatibility#uo-scanint) · [한국어](KO-UO-Topic-conversion-compatibility#uo-scanint)

<a name="uo-scanint-firme-c"></a>
### Firme C#

```csharp
int UO.ScanInt(object? textValue, object? startValue);
```

Trova il primo numero con segno double/hex nella stringa, a partire dalla posizione.

<a name="uo-scanint-parametri"></a>
### Parametri

- `textValue`: SMS tramite ToString. Cerca la prima corrispondenza dell'espressione regolare [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — int, posizione zero UTF-16. Limitato a 0..text.Length; non indicizzare da 1.

<a name="uo-scanint-valore-restituito"></a>
### Valore restituito

int è il primo numero a 32 bit riconosciuto. Non c'è corrispondenza o il numero non va bene - 0; uno zero reale dà anche 0.

<a name="uo-scanint-comportamento"></a>
### Comportamento

- Regex.Match viene applicato a Substring(start). Se la prima corrispondenza non riesce a convertire TryStr2Int, i numeri successivi non vengono cercati. La parte frazionaria, come .5, non è inclusa nel token numerico.
- Un inizio negativo diventa 0, un inizio oltre la fine della riga diventa text.Length e il risultato è 0. La linea originale non cambia.

<a name="uo-scanint-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-scanint-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.ScanInt("gold=123", 0);
UO.Print("ScanInt: " + Convert.ToString(result));
```

<a name="uo-scanint-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Trova il primo numero con segno double/hex nella stringa, a partire dalla posizione.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

<a name="uo-scanint-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Regex.Match viene applicato a Substring(start). Se la prima corrispondenza non riesce a convertire TryStr2Int, i numeri successivi non vengono cercati. La parte frazionaria, come .5, non è inclusa nel token numerico.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

<a name="uo-scanint-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Un inizio negativo diventa 0, un inizio oltre la fine della riga diventa text.Length e il risultato è 0. La linea originale non cambia.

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-scanint-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-scanint-uoscaninttextvalue-startvalue--uoscanintanyany"></a>
#### `UO.ScanInt(textValue, startValue)` — `UO.ScanInt(Any,Any)`

**Parametri:** `textValue` (Any), `startValue` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ScanInt`](IT-Runtime-Helpers-9#helper-93aa1a3abe2b81ca).
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `textValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(startValue)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(match.Value, out int value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int ScanInt(InjectionValue textValue, InjectionValue startValue)

        {

            string text = textValue.ToString() ?? string.Empty;

            int start = Math.Max(0, Math.Min(text.Length, NumberConversions.ToInt(startValue)));

            Match match = Regex.Match(text.Substring(start), @"[-+]?(?:0[xX][0-9A-Fa-f]+|\d+)", RegexOptions.CultureInvariant);

            return match.Success && NumberConversions.TryStr2Int(match.Value, out int value) ? value : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shutdownwindows"></a>
## UO.ShutdownWindows

[Українська](UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Русский](RU-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [English](EN-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Français](FR-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Español](ES-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [日本語](JA-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [한국어](KO-UO-Topic-conversion-compatibility#uo-shutdownwindows)

<a name="uo-shutdownwindows-firme-c"></a>
### Firme C#

```csharp
void UO.ShutdownWindows(object? state);
```

Rifiuta sempre un tentativo di arresto di Windows da uno script.

<a name="uo-shutdownwindows-parametri"></a>
### Parametri

- `state` — L'argomento legacy è memorizzato nella firma, ma non viene utilizzato: qualsiasi chiamata viene bloccata.

<a name="uo-shutdownwindows-valore-restituito"></a>
### Valore restituito

Non esiste un risultato normale: NativeSubrutineException con il messaggio "shutdownwindows è bloccato intenzionalmente: gli script potrebbero non arrestare Windows."

<a name="uo-shutdownwindows-comportamento"></a>
### Comportamento

- ExecuteLegacyManualAlias genera immediatamente un'eccezione. Non viene eseguito alcun arresto, riavvio o avvio di un processo esterno.
- Tutti e tre gli esempi mostrano deliberatamente chiamate proibite e falliscono quando vengono eseguiti. Non possono essere utilizzati come condizione per un arresto corretto.

<a name="uo-shutdownwindows-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-shutdownwindows-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
try { UO.ShutdownWindows(0); }
catch (Exception error) { UO.Print(error.Message); }
```

<a name="uo-shutdownwindows-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Rifiuta sempre un tentativo di arresto di Windows da uno script.

```csharp
UO.ShutdownWindows(0);
```

<a name="uo-shutdownwindows-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias genera immediatamente un'eccezione. Non viene eseguito alcun arresto, riavvio o avvio di un processo esterno.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ShutdownWindows(1);
    return null;
}
```

<a name="uo-shutdownwindows-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Tutti e tre gli esempi mostrano deliberatamente chiamate proibite e falliscono quando vengono eseguiti. Non possono essere utilizzati come condizione per un arresto corretto.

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
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shutdownwindows-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-shutdownwindows-uoshutdownwindowsstate--uoshutdownwindowsany"></a>
#### `UO.ShutdownWindows(state)` — `UO.ShutdownWindows(Any)`

**Parametri:** `state` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-1#helper-1a75130fcbd459ed).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "shutdownwindows":

                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

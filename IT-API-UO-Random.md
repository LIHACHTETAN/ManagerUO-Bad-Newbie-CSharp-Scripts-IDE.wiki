[Українська](API-UO-Random) · [Русский](RU-API-UO-Random) · [English](EN-API-UO-Random) · [Deutsch](DE-API-UO-Random) · [Français](FR-API-UO-Random) · [Italiano](IT-API-UO-Random) · [Español](ES-API-UO-Random) · [繁體中文](ZH-TW-API-UO-Random) · [日本語](JA-API-UO-Random) · [한국어](KO-API-UO-Random)

# UO.Random

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Random(object? arg0);
int UO.Random(object? arg0, object? arg1);
```

Restituisce un numero intero casuale. Il nuovo modulo UO.Random(min, max) seleziona il numero DAL min AL max compreso. Viene mantenuta la forma precedente UO.Random(max): seleziona da 0 a max−1. Il risultato può essere memorizzato in una variabile e utilizzato come ritardo, coordinata, indice o condizione.

## Parametri

- `min` — Il primo argomento della forma a due argomenti SOLO è il limite inferiore incluso, un numero intero da −2147483648 a 2147483647. Può essere negativo, zero o positivo. Non dovrebbe essere superiore al massimo Nella forma ad un argomento non c'è un minimo e il numero passato significa massimo.
- `max` — Nella forma a due argomenti, il secondo argomento, incluso il limite superiore int da −2147483648 a 2147483647. Nella precedente forma ad un argomento, un singolo argomento, limite superiore ESCLUSI, un numero intero da 0 a 2147483647; Random(0) restituisce 0. Non è consentito un massimo negativo sotto forma di un argomento.

## Valore restituito

int è un numero intero pseudo-casuale. Con due argomenti min ≤ risultato ≤ max; entrambi i confini possono cadere. Con un argomento positivo 0 ≤ risultato < max. È accettabile ripetere un numero estratto in precedenza: la squadra non seleziona numeri senza ripetizioni.

## Comportamento

- Sono supportate esattamente due forme: UO.Random(max) e UO.Random(min, max). Una chiamata senza argomenti non viene registrata. Per un intervallo "da e a", utilizzare due argomenti.
- Random(5, 5) restituisce sempre 5. Random(10, 1) segnala un errore di intervallo: i confini non vengono scambiati silenziosamente. Random(-10, -1) è corretto perché −10 è inferiore a −1.
- Entrambi i confini sono numeri interi int; per le frazioni decimali è possibile selezionare unità intere della scala desiderata e quindi dividere. Ad esempio, Random(0, 100) / 100.0 fornisce valori discreti da 0 a 1 con incrementi di 0,01.
- L'intervallo completo di Random(-2147483648, 2147483647) è accettabile. L'implementazione non aggiunge 1 a max int e quindi non eccede al limite superiore. Per intervalli ampi, viene utilizzato lo scarto dei valori aggiuntivi in ​​modo che il resto della divisione non distorca la selezione.
- La chiamata calcola il numero localmente, non invia pacchetti e non si interrompe. Per una pausa casuale, passa il risultato a UO.Wait. Lo script dovrebbe mantenere la latenza minima richiesta dal server.
- Memorizza il risultato in var se hai bisogno dello stesso numero più volte. Due chiamate separate a Random possono restituire valori diversi. Il comando non verifica se la casella selezionata è valida per il movimento o il trasferimento: questo viene verificato dal corrispondente comando di gioco.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Numero casuale da 1 a 6 - scrittura diretta

**Parametri e flusso di esecuzione:**

- il minimo diventa inferiore=1, il massimo diventa superiore=6. Ci sono esattamente sei valori possibili: 1, 2, 3, 4, 5 e 6.
- il rotolo memorizza un numero ricevuto. Print visualizza esattamente questo; Convert.ToString converte int in una stringa. Eseguendolo nuovamente si potrebbe ottenere lo stesso numero.

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

### 2. Pausa casuale tra 350 e 700 millisecondi - funzione script

**Parametri e flusso di esecuzione:**

- min=350 e max=700 definiscono i limiti di ritardo abilitati. Il risultato, come 350, 512 o 700, viene scritto in ritardo.
- UO.Wait riceve un argomento di ritardo in millisecondi. La pausa avviene in UO.Wait; Random calcola solo il numero.
- Scegli il limite inferiore in base alle azioni e ai requisiti del tuo server. Il ritardo casuale non sostituisce l'attesa della risposta del server se l'azione successiva necessita di tale risposta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

### 3. Seleziona una delle tre azioni come condizione - classe dello scenario

**Parametri e flusso di esecuzione:**

- min=1, max=3: la scelta è 1, 2 o 3. Ogni ramo corrisponde a uno dei numeri validi.
- La chiamata a Random viene eseguita una volta prima dell'if. Se lo richiami in ciascuna condizione, queste saranno elezioni diverse.
- Sostituisci Print con le azioni desiderate nel tuo script, mantenendo i controlli di condizione, intervallo e risposta del server per tali azioni.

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
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Seleziona un posto per MassMove all'interno dello zaino - script diretto

**Parametri e flusso di esecuzione:**

- Primo Random: min=50, max=90, risultato x. Secondo: min=60, max=100, risultato y. Queste sono due coordinate indipendenti all'interno del contenitore, non coordinate dello schermo o coordinate della mappa.
- In MassMove ritardo=350 ms, quantità=10 elementi interi, type=0 è determinato dal primo trasferimento manuale, destinazione=backpack, x/y sono presi dalle variabili, z=0.
- Dopo il comando trascinare il campione con il mouse dal contenitore originale. L'intera inclusione di MassMove utilizza una posizione selezionata. La randomizzazione della posizione di ogni singolo elemento richiede un ciclo con MoveItem separato anziché una singola chiamata a MassMove.
- Seleziona l'intervallo X/Y all'interno dell'area disponibile del tuo zaino. Il server può modificare la posizione degli elementi.

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

### 5. Offset negativo rispetto alla coordinata originale - funzione script

**Parametri e flusso di esecuzione:**

- In entrambe le chiamate sono possibili min=−2 e max=2: −2, −1, 0, 1, 2. GetX/GetY legge le coordinate del carattere senza argomenti.
- x/y è solo una cella calcolata in un quadrato attorno al carattere. Questo esempio non inizia a spostare o lanciare oggetti.
- Una cella casuale può essere impraticabile o oltre il confine della mappa. Prima dell'azione di gioco, utilizza le coordinate appropriate e i controlli del percorso.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

### 6. Compatibilità mantenuta con Random(max) - classe di scenario

**Parametri e flusso di esecuzione:**

- In Random(count) c'è solo max=10: nessun limite superiore, 0..9 possibile. Il numero 10 non appare.
- In Random(0, count−1) min=0 e max=9 inclusi: l'intervallo valido è lo stesso, ma la chiamata effettua una nuova scelta indipendente.
- il conteggio deve essere positivo per la selezione dell'indice. Il caso speciale compatibile Random(0)=0 non significa che la raccolta vuota ha un elemento nell'indice 0.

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
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

### 7. Confini uguali e gamma completa int - scrittura diretta

**Parametri e flusso di esecuzione:**

- min=7 e max=7 danno un unico risultato 7.
- min=−100 e max=−50 danno solo numeri negativi, inclusi entrambi i confini.
- L'ultima chiamata copre l'intero bit 32 int con segno. Il suo risultato può essere positivo, negativo o zero.
- I confini vengono passati dal più piccolo al più grande. La chiamata errata a Random(10, 1) si interrompe con il messaggio min non deve superare max; non è necessario utilizzarlo per un intervallo invertito.

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```

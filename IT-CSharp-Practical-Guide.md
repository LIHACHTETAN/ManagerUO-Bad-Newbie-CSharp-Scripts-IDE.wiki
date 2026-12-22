[Українська](CSharp-Practical-Guide) · [Русский](RU-CSharp-Practical-Guide) · [English](EN-CSharp-Practical-Guide) · [Deutsch](DE-CSharp-Practical-Guide) · [Français](FR-CSharp-Practical-Guide) · [Italiano](IT-CSharp-Practical-Guide) · [Español](ES-CSharp-Practical-Guide) · [繁體中文](ZH-TW-CSharp-Practical-Guide) · [日本語](JA-CSharp-Practical-Guide) · [한국어](KO-CSharp-Practical-Guide)

# Scegliere i costrutti C# nella pratica

[Guida pratica](IT-CSharp-Language-Manual) · [Funzionalità di C# 14](IT-CSharp-14-Examples) · [API del gioco](IT-Runtime-API-Alphabetical-Index)

Scegli il costrutto in base alla forma dei dati e alla durata dell’operazione. Esegui ogni esempio come file `.cs` separato in .NET 10. Per le azioni di gioco negli script `.csx` usa l’API della sessione attiva.

- [Leggere un numero](IT-CSharp-Practical-Guide#validated-input)
- [Scegliere un’azione dallo stato](IT-CSharp-Practical-Guide#state-pattern)
- [Insiemi e dizionari](IT-CSharp-Practical-Guide#state-collections)
- [Acquisire uno snapshot LINQ](IT-CSharp-Practical-Guide#query-snapshot)
- [Attendere con annullamento](IT-CSharp-Practical-Guide#async-cancellation)
- [Gestire la proprietà di uno stream](IT-CSharp-Practical-Guide#resource-ownership)
- [Record e JSON](IT-CSharp-Practical-Guide#structured-data)

<a id="validated-input"></a>

## Leggere un numero

Usa `TryParse` per i valori di configurazione e l’input dell’utente. Specifica la cultura per i dati destinati a software. `checked` rileva l’overflow quando il ritorno a un altro valore potrebbe nascondere un errore. [Leggere un numero](IT-CSharp-Conversions)

### Esempio breve

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count);
```

Output

```text
12
```

### Esempio dettagliato

```csharp
// PROJECT-EXAMPLE
using System;
using System.Globalization;

string input = "42";
if (!int.TryParse(input, NumberStyles.None, CultureInfo.InvariantCulture, out int amount))
    throw new ArgumentException("Expected a non-negative whole number.");

int remaining = checked(amount - 7);
Console.WriteLine(remaining);
```

Output

```text
35
```

<a id="state-pattern"></a>

## Scegliere un’azione dallo stato

Un’espressione switch è utile quando a uno stato corrisponde un solo risultato. I rami sono controllati in ordine. Quando ci sono più azioni o cambia lo stato di gioco, usa controlli espliciti con `if` o un’istruzione switch. [Scegliere un’azione dallo stato](IT-CSharp-Patterns)

### Esempio breve

```csharp
// PROJECT-EXAMPLE
int retries = 4;
string action = retries switch { >= 3 => "skip", _ => "try" };
System.Console.WriteLine(action);
```

Output

```text
skip
```

### Esempio dettagliato

```csharp
// PROJECT-EXAMPLE
using System;

var step = new Step(Completed: false, Attempts: 2);
string decision = step switch
{
    { Completed: true } => "done",
    { Attempts: >= 3 } => "skip",
    _ => "retry"
};
Console.WriteLine(decision);

sealed record Step(bool Completed, int Attempts);
```

Output

```text
retry
```

<a id="state-collections"></a>

## Insiemi e dizionari

Usa `HashSet<T>` per verificare l’appartenenza e memorizzare ID unici. `Dictionary<TKey, TValue>` associa un valore a ogni chiave. `List<T>` è adatta a sequenze ordinate che possono contenere duplicati. [Insiemi e dizionari](IT-CSharp-Collections)

### Esempio breve

```csharp
// PROJECT-EXAMPLE
using System.Collections.Generic;

var ids = new HashSet<int> { 2, 2, 3 };
System.Console.WriteLine(ids.Count);
```

Output

```text
2
```

### Esempio dettagliato

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

var visited = new HashSet<int>();
var amounts = new Dictionary<int, int>();
foreach (int id in new[] { 4, 8, 4 })
{
    if (visited.Add(id))
        amounts[id] = id * 2;
}
Console.WriteLine($"{amounts.Count}, {amounts[8]}");
```

Output

```text
2, 16
```

<a id="query-snapshot"></a>

## Acquisire uno snapshot LINQ

Una query `Where` legge l’origine a ogni enumerazione. Usa `ToArray()` quando il codice successivo deve vedere un unico snapshot. Per un solo passaggio, un array intermedio è spesso superfluo. [Acquisire uno snapshot LINQ](IT-CSharp-LINQ)

### Esempio breve

```csharp
// PROJECT-EXAMPLE
using System.Linq;

int[] snapshot = new[] { 2, 8 }.Where(n => n > 2).ToArray();
System.Console.WriteLine(snapshot[0]);
```

Output

```text
8
```

### Esempio dettagliato

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;
using System.Linq;

var values = new List<int> { 4, 7, 9 };
var query = values.Where(value => value >= 7);
int[] snapshot = query.ToArray();
values.Add(11);
Console.WriteLine($"{snapshot.Length}, {query.Count()}");
```

Output

```text
2, 3
```

<a id="async-cancellation"></a>

## Attendere con annullamento

Passa il token alle operazioni asincrone che supportano l’annullamento. Gestiscilo dove puoi terminare in modo pulito. Negli script di gioco, usa `WaitAsync` del motore per un’attesa annullabile. [Attendere con annullamento](IT-CSharp-Cancellation)

### Esempio breve

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("done");
```

Output

```text
done
```

### Esempio dettagliato

```csharp
// PROJECT-EXAMPLE
using System;
using System.Threading;
using System.Threading.Tasks;

using var cancel = new CancellationTokenSource();
cancel.Cancel();
try
{
    await Task.Delay(200, cancel.Token);
}
catch (OperationCanceledException) when (cancel.IsCancellationRequested)
{
    Console.WriteLine("cancelled");
}
```

Output

```text
cancelled
```

<a id="resource-ownership"></a>

## Gestire la proprietà di uno stream

Una dichiarazione `using var` rilascia la risorsa alla fine dell’ambito. Con `leaveOpen: true`, lo stream prestato a un oggetto di supporto resta utilizzabile quando questo termina la scrittura. [Gestire la proprietà di uno stream](IT-CSharp-Resources)

### Esempio breve

```csharp
// PROJECT-EXAMPLE
using var stream = new System.IO.MemoryStream();
stream.WriteByte(42);
System.Console.WriteLine(stream.Length);
```

Output

```text
1
```

### Esempio dettagliato

```csharp
// PROJECT-EXAMPLE
using System;
using System.IO;

using var stream = new MemoryStream();
using (var writer = new StreamWriter(stream, leaveOpen: true))
{
    writer.Write("oak");
}
Console.WriteLine(stream.Length);
```

Output

```text
3
```

<a id="structured-data"></a>

## Record e JSON

Un record è utile per modelli piccoli, come i parametri di un percorso. Dopo la deserializzazione, verifica `null` e le regole dell’applicazione. Una struttura JSON valida può contenere valori non ammessi. [Record e JSON](IT-CSharp-Files-JSON)

### Esempio breve

```csharp
// PROJECT-EXAMPLE
using System.Text.Json;

System.Console.WriteLine(JsonSerializer.Serialize(new { Count = 2 }));
```

Output

```text
{"Count":2}
```

### Esempio dettagliato

```csharp
// PROJECT-EXAMPLE
using System;
using System.Text.Json;

var original = new StepData("east", 6);
string json = JsonSerializer.Serialize(original);
var restored = JsonSerializer.Deserialize<StepData>(json)
    ?? throw new InvalidOperationException("Missing step data.");
Console.WriteLine($"{restored.Direction}, {restored.Cells}");

sealed record StepData(string Direction, int Cells);
```

Output

```text
east, 6
```

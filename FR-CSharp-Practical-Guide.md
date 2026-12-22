[Українська](CSharp-Practical-Guide) · [Русский](RU-CSharp-Practical-Guide) · [English](EN-CSharp-Practical-Guide) · [Deutsch](DE-CSharp-Practical-Guide) · [Français](FR-CSharp-Practical-Guide) · [Italiano](IT-CSharp-Practical-Guide) · [Español](ES-CSharp-Practical-Guide) · [繁體中文](ZH-TW-CSharp-Practical-Guide) · [日本語](JA-CSharp-Practical-Guide) · [한국어](KO-CSharp-Practical-Guide)

# Choisir les constructions C# en pratique

[Guide pratique](FR-CSharp-Language-Manual) · [Fonctionnalités de C# 14](FR-CSharp-14-Examples) · [API du jeu](FR-Runtime-API-Alphabetical-Index)

Choisissez selon la forme des données et la durée de l’opération. Exécutez chaque exemple comme un fichier `.cs` .NET 10 distinct. Pour les actions en jeu dans un `.csx`, utilisez l’API de la session active.

- [Lire un nombre](FR-CSharp-Practical-Guide#validated-input)
- [Choisir une action selon l’état](FR-CSharp-Practical-Guide#state-pattern)
- [Ensembles et dictionnaires](FR-CSharp-Practical-Guide#state-collections)
- [Capturer un instantané LINQ](FR-CSharp-Practical-Guide#query-snapshot)
- [Attendre avec annulation](FR-CSharp-Practical-Guide#async-cancellation)
- [Gérer la propriété d’un flux](FR-CSharp-Practical-Guide#resource-ownership)
- [Records et JSON](FR-CSharp-Practical-Guide#structured-data)

<a id="validated-input"></a>

## Lire un nombre

Utilisez `TryParse` pour les paramètres et les saisies. Spécifiez une culture pour les données lues par la machine. `checked` détecte un dépassement qui pourrait masquer une erreur de calcul. [Lire un nombre](FR-CSharp-Conversions)

### Exemple court

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count);
```

Sortie

```text
12
```

### Exemple détaillé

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

Sortie

```text
35
```

<a id="state-pattern"></a>

## Choisir une action selon l’état

Une expression switch convient lorsqu’un état donne un seul résultat. Ses branches sont vérifiées dans l’ordre. Préférez des vérifications explicites avec `if` ou une instruction switch pour plusieurs actions ou une modification du jeu. [Choisir une action selon l’état](FR-CSharp-Patterns)

### Exemple court

```csharp
// PROJECT-EXAMPLE
int retries = 4;
string action = retries switch { >= 3 => "skip", _ => "try" };
System.Console.WriteLine(action);
```

Sortie

```text
skip
```

### Exemple détaillé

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

Sortie

```text
retry
```

<a id="state-collections"></a>

## Ensembles et dictionnaires

Un `HashSet<T>` vérifie l’appartenance et stocke des identifiants uniques. Un `Dictionary<TKey, TValue>` associe une valeur à chaque clé. Une `List<T>` convient à une séquence ordonnée avec doublons possibles. [Ensembles et dictionnaires](FR-CSharp-Collections)

### Exemple court

```csharp
// PROJECT-EXAMPLE
using System.Collections.Generic;

var ids = new HashSet<int> { 2, 2, 3 };
System.Console.WriteLine(ids.Count);
```

Sortie

```text
2
```

### Exemple détaillé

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

Sortie

```text
2, 16
```

<a id="query-snapshot"></a>

## Capturer un instantané LINQ

Une requête `Where` lit sa source à chaque énumération. Appelez `ToArray()` si la suite du traitement doit observer un même instantané. Un tableau intermédiaire est généralement superflu pour un seul passage. [Capturer un instantané LINQ](FR-CSharp-LINQ)

### Exemple court

```csharp
// PROJECT-EXAMPLE
using System.Linq;

int[] snapshot = new[] { 2, 8 }.Where(n => n > 2).ToArray();
System.Console.WriteLine(snapshot[0]);
```

Sortie

```text
8
```

### Exemple détaillé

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

Sortie

```text
2, 3
```

<a id="async-cancellation"></a>

## Attendre avec annulation

Transmettez le jeton aux opérations asynchrones qui gèrent l’annulation. Interceptez-la là où vous pouvez terminer proprement. Dans un script de jeu, utilisez `WaitAsync` du moteur pour une attente annulable. [Attendre avec annulation](FR-CSharp-Cancellation)

### Exemple court

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("done");
```

Sortie

```text
done
```

### Exemple détaillé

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

Sortie

```text
cancelled
```

<a id="resource-ownership"></a>

## Gérer la propriété d’un flux

Une déclaration `using var` libère la ressource à la fin de sa portée. Si l’objet enveloppant emprunte le flux, `leaveOpen: true` laisse le flux utilisable après l’écriture. [Gérer la propriété d’un flux](FR-CSharp-Resources)

### Exemple court

```csharp
// PROJECT-EXAMPLE
using var stream = new System.IO.MemoryStream();
stream.WriteByte(42);
System.Console.WriteLine(stream.Length);
```

Sortie

```text
1
```

### Exemple détaillé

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

Sortie

```text
3
```

<a id="structured-data"></a>

## Records et JSON

Utilisez un record pour un petit modèle de données, comme des paramètres de trajet. Après désérialisation, vérifiez `null` et les règles de l’application. Un JSON bien formé peut contenir des valeurs invalides. [Records et JSON](FR-CSharp-Files-JSON)

### Exemple court

```csharp
// PROJECT-EXAMPLE
using System.Text.Json;

System.Console.WriteLine(JsonSerializer.Serialize(new { Count = 2 }));
```

Sortie

```text
{"Count":2}
```

### Exemple détaillé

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

Sortie

```text
east, 6
```

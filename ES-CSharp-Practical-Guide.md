[Українська](CSharp-Practical-Guide) · [Русский](RU-CSharp-Practical-Guide) · [English](EN-CSharp-Practical-Guide) · [Deutsch](DE-CSharp-Practical-Guide) · [Français](FR-CSharp-Practical-Guide) · [Italiano](IT-CSharp-Practical-Guide) · [Español](ES-CSharp-Practical-Guide) · [繁體中文](ZH-TW-CSharp-Practical-Guide) · [日本語](JA-CSharp-Practical-Guide) · [한국어](KO-CSharp-Practical-Guide)

# Elegir construcciones de C# en la práctica

[Guía práctica](ES-CSharp-Language-Manual) · [Características de C# 14](ES-CSharp-14-Examples) · [API del juego](ES-Runtime-API-Alphabetical-Index)

Elige según la forma de los datos y la duración de la operación. Ejecuta cada ejemplo como un archivo `.cs` independiente en .NET 10. Para las acciones de juego en `.csx`, usa la API de la sesión activa.

- [Leer un número](ES-CSharp-Practical-Guide#validated-input)
- [Elegir una acción según el estado](ES-CSharp-Practical-Guide#state-pattern)
- [Conjuntos y diccionarios](ES-CSharp-Practical-Guide#state-collections)
- [Tomar una instantánea de LINQ](ES-CSharp-Practical-Guide#query-snapshot)
- [Esperar con cancelación](ES-CSharp-Practical-Guide#async-cancellation)
- [Gestionar la propiedad de un flujo](ES-CSharp-Practical-Guide#resource-ownership)
- [Registros y JSON](ES-CSharp-Practical-Guide#structured-data)

<a id="validated-input"></a>

## Leer un número

Usa `TryParse` para parámetros de configuración y entradas del usuario. Indica la referencia cultural de los datos destinados a aplicaciones. `checked` detecta un desbordamiento que podría ocultar un cálculo incorrecto. [Leer un número](ES-CSharp-Conversions)

### Ejemplo breve

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count);
```

Salida

```text
12
```

### Ejemplo detallado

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

Salida

```text
35
```

<a id="state-pattern"></a>

## Elegir una acción según el estado

Una expresión switch resulta útil cuando cada estado produce un resultado. Las ramas se comprueban en orden. Usa `if` o una instrucción switch con controles explícitos cuando haya varias acciones o cambie el estado del juego. [Elegir una acción según el estado](ES-CSharp-Patterns)

### Ejemplo breve

```csharp
// PROJECT-EXAMPLE
int retries = 4;
string action = retries switch { >= 3 => "skip", _ => "try" };
System.Console.WriteLine(action);
```

Salida

```text
skip
```

### Ejemplo detallado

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

Salida

```text
retry
```

<a id="state-collections"></a>

## Conjuntos y diccionarios

Usa `HashSet<T>` para comprobar pertenencia y guardar identificadores únicos. `Dictionary<TKey, TValue>` asocia un valor a cada clave. `List<T>` sirve para secuencias ordenadas que pueden tener duplicados. [Conjuntos y diccionarios](ES-CSharp-Collections)

### Ejemplo breve

```csharp
// PROJECT-EXAMPLE
using System.Collections.Generic;

var ids = new HashSet<int> { 2, 2, 3 };
System.Console.WriteLine(ids.Count);
```

Salida

```text
2
```

### Ejemplo detallado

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

Salida

```text
2, 16
```

<a id="query-snapshot"></a>

## Tomar una instantánea de LINQ

Una consulta `Where` lee su origen cada vez que se enumera. Usa `ToArray()` si el código posterior necesita observar una sola instantánea. Para un recorrido único, una matriz adicional suele sobrar. [Tomar una instantánea de LINQ](ES-CSharp-LINQ)

### Ejemplo breve

```csharp
// PROJECT-EXAMPLE
using System.Linq;

int[] snapshot = new[] { 2, 8 }.Where(n => n > 2).ToArray();
System.Console.WriteLine(snapshot[0]);
```

Salida

```text
8
```

### Ejemplo detallado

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

Salida

```text
2, 3
```

<a id="async-cancellation"></a>

## Esperar con cancelación

Pasa el token a operaciones asíncronas que admitan cancelación. Captúrala donde puedas terminar correctamente. En scripts de juego, usa `WaitAsync` del motor para una espera cancelable. [Esperar con cancelación](ES-CSharp-Cancellation)

### Ejemplo breve

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("done");
```

Salida

```text
done
```

### Ejemplo detallado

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

Salida

```text
cancelled
```

<a id="resource-ownership"></a>

## Gestionar la propiedad de un flujo

Una declaración `using var` libera el recurso al salir de su ámbito. Si un contenedor solo toma prestado el flujo, `leaveOpen: true` permite seguir usando el flujo al terminar la escritura. [Gestionar la propiedad de un flujo](ES-CSharp-Resources)

### Ejemplo breve

```csharp
// PROJECT-EXAMPLE
using var stream = new System.IO.MemoryStream();
stream.WriteByte(42);
System.Console.WriteLine(stream.Length);
```

Salida

```text
1
```

### Ejemplo detallado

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

Salida

```text
3
```

<a id="structured-data"></a>

## Registros y JSON

Un registro sirve para modelos pequeños de datos, como parámetros de ruta. Tras deserializar, comprueba `null` y las reglas de la aplicación. La estructura válida de un JSON puede contener valores inválidos. [Registros y JSON](ES-CSharp-Files-JSON)

### Ejemplo breve

```csharp
// PROJECT-EXAMPLE
using System.Text.Json;

System.Console.WriteLine(JsonSerializer.Serialize(new { Count = 2 }));
```

Salida

```text
{"Count":2}
```

### Ejemplo detallado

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

Salida

```text
east, 6
```

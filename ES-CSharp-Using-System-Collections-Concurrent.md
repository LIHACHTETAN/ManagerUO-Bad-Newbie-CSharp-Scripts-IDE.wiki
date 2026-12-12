[Українська](CSharp-Using-System-Collections-Concurrent) · [Русский](RU-CSharp-Using-System-Collections-Concurrent) · [English](EN-CSharp-Using-System-Collections-Concurrent) · [Deutsch](DE-CSharp-Using-System-Collections-Concurrent) · [Français](FR-CSharp-Using-System-Collections-Concurrent) · [Italiano](IT-CSharp-Using-System-Collections-Concurrent) · [Español](ES-CSharp-Using-System-Collections-Concurrent) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Concurrent) · [日本語](JA-CSharp-Using-System-Collections-Concurrent) · [한국어](KO-CSharp-Using-System-Collections-Concurrent)

# `using System.Collections.Concurrent;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Colecciones seguras frente a accesos concurrentes.

Tipo representativo `ConcurrentQueue<T>`.

## Cuándo usarlo

Pasa mensajes entre tareas mediante ConcurrentQueue.

## Disponibilidad en el motor

- Directiva explícita `using System.Collections.Concurrent;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`

## Ejemplo breve · .cs

```csharp
using System.Collections.Concurrent;

System.Console.WriteLine(typeof(ConcurrentQueue<int>).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Inventory refreshed");
if (queue.TryDequeue(out var message)) Console.WriteLine(message);
```

## Temas relacionados

- [Microsoft Learn · System.Collections.Concurrent](https://learn.microsoft.com/dotnet/api/system.collections.concurrent?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-10.0`

[Українська](CSharp-Using-System-Collections-Immutable) · [Русский](RU-CSharp-Using-System-Collections-Immutable) · [English](EN-CSharp-Using-System-Collections-Immutable) · [Deutsch](DE-CSharp-Using-System-Collections-Immutable) · [Français](FR-CSharp-Using-System-Collections-Immutable) · [Italiano](IT-CSharp-Using-System-Collections-Immutable) · [Español](ES-CSharp-Using-System-Collections-Immutable) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Immutable) · [日本語](JA-CSharp-Using-System-Collections-Immutable) · [한국어](KO-CSharp-Using-System-Collections-Immutable)

# `using System.Collections.Immutable;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Colecciones inmutables cuya edición produce una versión nueva.

Tipo representativo `ImmutableArray<T>`.

## Cuándo usarlo

Conserva la instantánea anterior del inventario mientras creas la siguiente.

## Disponibilidad en el motor

- Directiva explícita `using System.Collections.Immutable;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.Immutable.dll`

## Ejemplo breve · .cs

```csharp
using System.Collections.Immutable;

System.Console.WriteLine(typeof(ImmutableArray<int>).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections.Immutable;

var before = ImmutableArray.Create(12, 18);
var after = before.Add(25);
Console.WriteLine($"{before.Length} -> {after.Length}");
```

## Temas relacionados

- [Microsoft Learn · System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-10.0`

[Українська](CSharp-Using-System-Collections-Frozen) · [Русский](RU-CSharp-Using-System-Collections-Frozen) · [English](EN-CSharp-Using-System-Collections-Frozen) · [Deutsch](DE-CSharp-Using-System-Collections-Frozen) · [Français](FR-CSharp-Using-System-Collections-Frozen) · [Italiano](IT-CSharp-Using-System-Collections-Frozen) · [Español](ES-CSharp-Using-System-Collections-Frozen) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Frozen) · [日本語](JA-CSharp-Using-System-Collections-Frozen) · [한국어](KO-CSharp-Using-System-Collections-Frozen)

# `using System.Collections.Frozen;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Colecciones de solo lectura optimizadas para buscar tras su creación.

Tipo representativo `FrozenDictionary<TKey,TValue>`.

## Cuándo usarlo

Construye una vez un catálogo que se consulta repetidamente.

## Disponibilidad en el motor

- Directiva explícita `using System.Collections.Frozen;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.Immutable.dll`

## Ejemplo breve · .cs

```csharp
using System.Collections.Frozen;

System.Console.WriteLine(typeof(FrozenDictionary<string,int>).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections.Frozen;
using System.Collections.Generic;

var items = new Dictionary<int, string> { [42] = "iron" }.ToFrozenDictionary();
Console.WriteLine(items[42]);
```

## Temas relacionados

- [Microsoft Learn · System.Collections.Frozen](https://learn.microsoft.com/dotnet/api/system.collections.frozen?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.frozen?view=net-10.0`

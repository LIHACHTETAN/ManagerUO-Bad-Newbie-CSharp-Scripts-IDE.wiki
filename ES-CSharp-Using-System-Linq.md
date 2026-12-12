[Українська](CSharp-Using-System-Linq) · [Русский](RU-CSharp-Using-System-Linq) · [English](EN-CSharp-Using-System-Linq) · [Deutsch](DE-CSharp-Using-System-Linq) · [Français](FR-CSharp-Using-System-Linq) · [Italiano](IT-CSharp-Using-System-Linq) · [Español](ES-CSharp-Using-System-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Linq) · [日本語](JA-CSharp-Using-System-Linq) · [한국어](KO-CSharp-Using-System-Linq)

# `using System.Linq;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Filtra, transforma, agrupa, combina y agrega secuencias.

Tipo representativo `Enumerable`.

## Cuándo usarlo

Filtra con `Where` y ordena con `Order` los valores superiores a un umbral, y llama a `ToArray` si necesitas entregar un resultado materializado.

## Disponibilidad en el motor

- Se importa automáticamente en .csx `using System.Linq;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.Immutable.dll`, `System.Linq.AsyncEnumerable.dll`, `System.Linq.Expressions.dll`, `System.Linq.Parallel.dll`, `System.Linq.Queryable.dll`, `System.Linq.dll`
- El ensamblado reenvía tipos a otra DLL `System.Linq.Expressions.dll`, `System.Linq.Parallel.dll`, `System.Linq.Queryable.dll`, `System.Linq.dll`

## Ejemplo breve · .cs

```csharp
using System.Linq;

System.Console.WriteLine(typeof(Enumerable).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Linq;
using System;

int[] hits = [22, 80, 41];
int[] healthy = hits.Where(hp => hp >= 40).Order().ToArray();
Console.WriteLine(string.Join(", ", healthy));
```

## Temas relacionados

- [Microsoft Learn · System.Linq](https://learn.microsoft.com/dotnet/api/system.linq?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

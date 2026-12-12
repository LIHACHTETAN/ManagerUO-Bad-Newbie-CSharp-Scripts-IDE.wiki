[Українська](CSharp-Using-System-Dynamic) · [Русский](RU-CSharp-Using-System-Dynamic) · [English](EN-CSharp-Using-System-Dynamic) · [Deutsch](DE-CSharp-Using-System-Dynamic) · [Français](FR-CSharp-Using-System-Dynamic) · [Italiano](IT-CSharp-Using-System-Dynamic) · [Español](ES-CSharp-Using-System-Dynamic) · [繁體中文](ZH-TW-CSharp-Using-System-Dynamic) · [日本語](JA-CSharp-Using-System-Dynamic) · [한국어](KO-CSharp-Using-System-Dynamic)

# `using System.Dynamic;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Abstracciones de enlace dinámico y estructuras de objetos ampliables.

Tipo representativo `ExpandoObject`.

## Cuándo usarlo

Crea un objeto temporal cuyos miembros se agregan en tiempo de ejecución desde un adaptador de compatibilidad.

## Disponibilidad en el motor

- Directiva explícita `using System.Dynamic;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Linq.Expressions.dll`
- El ensamblado reenvía tipos a otra DLL `System.Linq.Expressions.dll`

## Ejemplo breve · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

## Temas relacionados

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`

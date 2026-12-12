[Українська](CSharp-Using-System-Linq-Expressions) · [Русский](RU-CSharp-Using-System-Linq-Expressions) · [English](EN-CSharp-Using-System-Linq-Expressions) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions) · [Français](FR-CSharp-Using-System-Linq-Expressions) · [Italiano](IT-CSharp-Using-System-Linq-Expressions) · [Español](ES-CSharp-Using-System-Linq-Expressions) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions) · [日本語](JA-CSharp-Using-System-Linq-Expressions) · [한국어](KO-CSharp-Using-System-Linq-Expressions)

# `using System.Linq.Expressions;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Construye árboles de expresión inspeccionables para consultas o reglas dinámicas.

Tipo representativo `Expression`.

## Cuándo usarlo

Usa `Expression<Func<…>>` para una condición que debe inspeccionar un generador de consultas o que construyes antes de compilarla como delegado.

## Disponibilidad en el motor

- Directiva explícita `using System.Linq.Expressions;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Linq.Expressions.dll`
- El ensamblado reenvía tipos a otra DLL `System.Linq.Expressions.dll`

## Ejemplo breve · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

## Temas relacionados

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

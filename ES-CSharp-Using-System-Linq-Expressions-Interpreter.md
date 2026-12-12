[Українська](CSharp-Using-System-Linq-Expressions-Interpreter) · [Русский](RU-CSharp-Using-System-Linq-Expressions-Interpreter) · [English](EN-CSharp-Using-System-Linq-Expressions-Interpreter) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions-Interpreter) · [Français](FR-CSharp-Using-System-Linq-Expressions-Interpreter) · [Italiano](IT-CSharp-Using-System-Linq-Expressions-Interpreter) · [Español](ES-CSharp-Using-System-Linq-Expressions-Interpreter) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions-Interpreter) · [日本語](JA-CSharp-Using-System-Linq-Expressions-Interpreter) · [한국어](KO-CSharp-Using-System-Linq-Expressions-Interpreter)

# `using System.Linq.Expressions.Interpreter;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene la infraestructura del intérprete de árboles de expresión.

Tipo representativo `LightLambda`.

## Cuándo usarlo

Si la generación de código está restringida, usa `Compile(preferInterpretation: true)` con un árbol compatible y verifica el resultado en el entorno de destino.

## Disponibilidad en el motor

- Directiva explícita `using System.Linq.Expressions.Interpreter;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Linq.Expressions.dll`

## Ejemplo breve · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

## Temas relacionados

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

[Українська](CSharp-Keyword-when-filter-condition) · [Русский](RU-CSharp-Keyword-when-filter-condition) · [English](EN-CSharp-Keyword-when-filter-condition) · [Deutsch](DE-CSharp-Keyword-when-filter-condition) · [Français](FR-CSharp-Keyword-when-filter-condition) · [Italiano](IT-CSharp-Keyword-when-filter-condition) · [Español](ES-CSharp-Keyword-when-filter-condition) · [繁體中文](ZH-TW-CSharp-Keyword-when-filter-condition) · [日本語](JA-CSharp-Keyword-when-filter-condition) · [한국어](KO-CSharp-Keyword-when-filter-condition)

# C#: `when` es la condición del filtro

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Filtra una excepción de captura o agrega una condición a la rama de coincidencia de patrones.

## Sintaxis

```csharp
catch (Exception e) when (condition) / case pattern when condition:
```

## Ejemplo 1: forma básica

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        try { throw new ArgumentException("sample", "count"); }
        catch (ArgumentException error) when (error.ParamName == "count") { Console.WriteLine("Handled count"); }
    }
}
```

## Ejemplo 2: otra forma práctica

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        object value = 20;
        switch (value) { case int number when number > 10: Console.WriteLine("Large"); break; case int: Console.WriteLine("Small"); break; }
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/when).

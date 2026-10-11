[Українська](CSharp-Operator-Alias-Qualifier) · [Русский](RU-CSharp-Operator-Alias-Qualifier) · [English](EN-CSharp-Operator-Alias-Qualifier) · [Deutsch](DE-CSharp-Operator-Alias-Qualifier) · [Français](FR-CSharp-Operator-Alias-Qualifier) · [Italiano](IT-CSharp-Operator-Alias-Qualifier) · [Español](ES-CSharp-Operator-Alias-Qualifier) · [繁體中文](ZH-TW-CSharp-Operator-Alias-Qualifier) · [日本語](JA-CSharp-Operator-Alias-Qualifier) · [한국어](KO-CSharp-Operator-Alias-Qualifier)

# Calificador de apodo

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Hace referencia a un espacio de nombres a través de un alias global o especificado. El alias externo puede distinguir tipos del mismo nombre en diferentes ensamblados.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
global::System.Console.WriteLine("Ready");
```

Resultado:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
global::Namespace.Type / alias::Type
```

## Ejemplo 1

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
        global::System.Console.WriteLine(typeof(global::System.String).Name);
    }
}
```

## Ejemplo 2

```csharp
using Core = System;
public static class Program { public static void Main() { Core::Console.WriteLine(Core::Math.Abs(-4)); } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/namespace-alias-qualifier).

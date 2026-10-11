[Українська](CSharp-Operator-Alias-Qualifier) · [Русский](RU-CSharp-Operator-Alias-Qualifier) · [English](EN-CSharp-Operator-Alias-Qualifier) · [Deutsch](DE-CSharp-Operator-Alias-Qualifier) · [Français](FR-CSharp-Operator-Alias-Qualifier) · [Italiano](IT-CSharp-Operator-Alias-Qualifier) · [Español](ES-CSharp-Operator-Alias-Qualifier) · [繁體中文](ZH-TW-CSharp-Operator-Alias-Qualifier) · [日本語](JA-CSharp-Operator-Alias-Qualifier) · [한국어](KO-CSharp-Operator-Alias-Qualifier)

# Nickname qualifier

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Refers to a namespace via a global or specified alias. extern alias can distinguish types of the same name in different assemblies.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
global::System.Console.WriteLine("Ready");
```

Result:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
global::Namespace.Type / alias::Type
```

## Example 1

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

## Example 2

```csharp
using Core = System;
public static class Program { public static void Main() { Core::Console.WriteLine(Core::Math.Abs(-4)); } }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/namespace-alias-qualifier).

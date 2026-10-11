[Українська](CSharp-Directive-Line) · [Русский](RU-CSharp-Directive-Line) · [English](EN-CSharp-Directive-Line) · [Deutsch](DE-CSharp-Directive-Line) · [Français](FR-CSharp-Directive-Line) · [Italiano](IT-CSharp-Directive-Line) · [Español](ES-CSharp-Directive-Line) · [繁體中文](ZH-TW-CSharp-Directive-Line) · [日本語](JA-CSharp-Directive-Line) · [한국어](KO-CSharp-Directive-Line)

# Affichage des positions initiales

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Modifie le numéro de ligne et le nom du fichier dans les diagnostics ou masque la section du débogueur. Ne modifie pas les actions effectuées.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#line 100 "Original.cs"
System.Console.WriteLine("Mapped");
#line default
```

Résultat:

```text
Mapped
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
#line number "file" / #line hidden / #line default
```

## Exemple 1

```csharp
#line 100 "Original.cs"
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
        Console.WriteLine("Mapped");
    }
}
```

## Exemple 2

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
        #line hidden
        int value = 3;
        #line default
        Console.WriteLine(value);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).

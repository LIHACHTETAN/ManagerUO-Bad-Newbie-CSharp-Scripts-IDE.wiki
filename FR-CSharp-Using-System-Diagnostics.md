[Українська](CSharp-Using-System-Diagnostics) · [Русский](RU-CSharp-Using-System-Diagnostics) · [English](EN-CSharp-Using-System-Diagnostics) · [Deutsch](DE-CSharp-Using-System-Diagnostics) · [Français](FR-CSharp-Using-System-Diagnostics) · [Italiano](IT-CSharp-Using-System-Diagnostics) · [Español](ES-CSharp-Using-System-Diagnostics) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics) · [日本語](JA-CSharp-Using-System-Diagnostics) · [한국어](KO-CSharp-Using-System-Diagnostics)

# `using System.Diagnostics;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Mesure de durée, traçage et diagnostic des processus.

Type représentatif `Stopwatch`.

## Quand l’utiliser

Mesurez la durée d’une étape avec Stopwatch.

## Disponibilité dans le moteur

- Directive explicite `using System.Diagnostics;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Diagnostics.DiagnosticSource.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Diagnostics.EventLog.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.PerformanceCounter.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.StackTrace.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

```csharp
using System.Diagnostics;

System.Console.WriteLine(typeof(Stopwatch).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Diagnostics;

var stopwatch = Stopwatch.StartNew();
int squared = 42 * 42;
stopwatch.Stop();
Console.WriteLine($"{squared}: {stopwatch.Elapsed.TotalMilliseconds:F3} ms");
```

## Rubriques associées

- [Microsoft Learn · System.Diagnostics](https://learn.microsoft.com/dotnet/api/system.diagnostics?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-10.0`

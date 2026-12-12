[Українська](CSharp-Using-System-Diagnostics) · [Русский](RU-CSharp-Using-System-Diagnostics) · [English](EN-CSharp-Using-System-Diagnostics) · [Deutsch](DE-CSharp-Using-System-Diagnostics) · [Français](FR-CSharp-Using-System-Diagnostics) · [Italiano](IT-CSharp-Using-System-Diagnostics) · [Español](ES-CSharp-Using-System-Diagnostics) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics) · [日本語](JA-CSharp-Using-System-Diagnostics) · [한국어](KO-CSharp-Using-System-Diagnostics)

# `using System.Diagnostics;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Zeitmessung, Ablaufverfolgung und Prozessdiagnose.

Beispieltyp `Stopwatch`.

## Wann verwenden

Miss Dauern mit einer monotonen Stoppuhr.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Diagnostics;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Diagnostics.DiagnosticSource.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.EventLog.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.PerformanceCounter.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.StackTrace.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Diagnostics;

System.Console.WriteLine(typeof(Stopwatch).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Diagnostics;

var stopwatch = Stopwatch.StartNew();
int squared = 42 * 42;
stopwatch.Stop();
Console.WriteLine($"{squared}: {stopwatch.Elapsed.TotalMilliseconds:F3} ms");
```

## Verwandte Themen

- [Microsoft Learn · System.Diagnostics](https://learn.microsoft.com/dotnet/api/system.diagnostics?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-10.0`

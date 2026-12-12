[Українська](CSharp-Using-System-Diagnostics) · [Русский](RU-CSharp-Using-System-Diagnostics) · [English](EN-CSharp-Using-System-Diagnostics) · [Deutsch](DE-CSharp-Using-System-Diagnostics) · [Français](FR-CSharp-Using-System-Diagnostics) · [Italiano](IT-CSharp-Using-System-Diagnostics) · [Español](ES-CSharp-Using-System-Diagnostics) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics) · [日本語](JA-CSharp-Using-System-Diagnostics) · [한국어](KO-CSharp-Using-System-Diagnostics)

# `using System.Diagnostics;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Вимірювання часу, зневадження, трасування й робота з процесами.

Основний тип `Stopwatch`.

## Коли використовувати

Вимірювання тривалості операції монотонним секундоміром.

## Підключення в рушії

- Явна директива `using System.Diagnostics;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Diagnostics.DiagnosticSource.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Diagnostics.EventLog.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.PerformanceCounter.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.StackTrace.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

```csharp
using System.Diagnostics;

System.Console.WriteLine(typeof(Stopwatch).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Diagnostics;

var stopwatch = Stopwatch.StartNew();
int squared = 42 * 42;
stopwatch.Stop();
Console.WriteLine($"{squared}: {stopwatch.Elapsed.TotalMilliseconds:F3} ms");
```

## Дивіться також

- [Microsoft Learn · System.Diagnostics](https://learn.microsoft.com/dotnet/api/system.diagnostics?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-10.0`

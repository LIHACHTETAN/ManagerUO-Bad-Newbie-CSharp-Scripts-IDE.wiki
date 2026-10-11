[Українська](CSharp-Keyword-extern) · [Русский](RU-CSharp-Keyword-extern) · [English](EN-CSharp-Keyword-extern) · [Deutsch](DE-CSharp-Keyword-extern) · [Français](FR-CSharp-Keyword-extern) · [Italiano](IT-CSharp-Keyword-extern) · [Español](ES-CSharp-Keyword-extern) · [繁體中文](ZH-TW-CSharp-Keyword-extern) · [日本語](JA-CSharp-Keyword-extern) · [한국어](KO-CSharp-Keyword-extern)

# C#: `extern`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Deklariert ein Mitglied, das außerhalb des C#-Codes implementiert ist; typisch für natives Interop über DllImport. Externer Alias ​​gibt einen externen Assembly-Alias ​​an.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
class NativeMethods
{
    [System.Runtime.InteropServices.DllImport("kernel32.dll")]
    public static extern uint GetCurrentProcessId();
}
```

Nur eine Deklaration: Der Code wird als Bibliothek kompiliert; zum Ausführen ist ein Aufruf aus Main erforderlich.

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
[DllImport(...)] public static extern ReturnType Method(...);
```

Diese beiden nativen Beispiele gelten für Windows. Bibliotheksname, ABI und Funktionsverfügbarkeit sind plattformabhängig; Die Kompilierung selbst prüft nicht, ob sie vorhanden sind.

## Beispiel 1: Grundform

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
        Console.WriteLine(Native.GetCurrentProcessId());
    }
}
public static class Native { [DllImport("kernel32.dll")] public static extern uint GetCurrentProcessId(); }
```

## Beispiel 2: eine weitere praktische Form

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
        Console.WriteLine(Native.GetTickCount64());
    }
}
public static class Native { [DllImport("kernel32.dll")] public static extern ulong GetTickCount64(); }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extern).

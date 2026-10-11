[Українська](CSharp-Keyword-goto) · [Русский](RU-CSharp-Keyword-goto) · [English](EN-CSharp-Keyword-goto) · [Deutsch](DE-CSharp-Keyword-goto) · [Français](FR-CSharp-Keyword-goto) · [Italiano](IT-CSharp-Keyword-goto) · [Español](ES-CSharp-Keyword-goto) · [繁體中文](ZH-TW-CSharp-Keyword-goto) · [日本語](JA-CSharp-Keyword-goto) · [한국어](KO-CSharp-Keyword-goto)

# C#: `goto`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Переходить до мітки, case або default у доступній області. Застосовується обережно: довільні переходи ускладнюють читання.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
goto finished;
finished:
System.Console.WriteLine("Done");
```

Результат:

```text
Done
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
goto label; / goto case value; / goto default;
```

## Приклад 1: базова форма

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
        int attempt = 0;
        retry:
        attempt++;
        Console.WriteLine(attempt);
        if (attempt < 3) goto retry;
    }
}
```

## Приклад 2: інша практична форма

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
        int state = 1;
        switch (state) { case 1: Console.WriteLine("Prepare"); goto case 2; case 2: Console.WriteLine("Execute"); break; default: Console.WriteLine("Stop"); break; }
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-goto-statement).

[Українська](CSharp-Keyword-case) · [Русский](RU-CSharp-Keyword-case) · [English](EN-CSharp-Keyword-case) · [Deutsch](DE-CSharp-Keyword-case) · [Français](FR-CSharp-Keyword-case) · [Italiano](IT-CSharp-Keyword-case) · [Español](ES-CSharp-Keyword-case) · [繁體中文](ZH-TW-CSharp-Keyword-case) · [日本語](JA-CSharp-Keyword-case) · [한국어](KO-CSharp-Keyword-case)

# C#: `case`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Оголошує гілку оператора switch; підтримує значення, типи, образи та when-умови.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int state = 1;
switch (state)
{
    case 1: System.Console.WriteLine("Ready"); break;
    default: System.Console.WriteLine("Unknown"); break;
}
```

Результат:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
switch (value) { case pattern: ...; break; default: ...; break; }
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
        int state = 2;
        switch (state) { case 0: Console.WriteLine("Idle"); break; case 1: case 2: Console.WriteLine("Active"); break; default: Console.WriteLine("Other"); break; }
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
        object value = 12;
        switch (value) { case int number when number > 10: Console.WriteLine(number); break; case string text: Console.WriteLine(text); break; default: Console.WriteLine("Unknown"); break; }
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-switch-statement).

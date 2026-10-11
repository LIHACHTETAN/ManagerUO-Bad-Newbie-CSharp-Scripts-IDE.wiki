[Українська](CSharp-Keyword-break) · [Русский](RU-CSharp-Keyword-break) · [English](EN-CSharp-Keyword-break) · [Deutsch](DE-CSharp-Keyword-break) · [Français](FR-CSharp-Keyword-break) · [Italiano](IT-CSharp-Keyword-break) · [Español](ES-CSharp-Keyword-break) · [繁體中文](ZH-TW-CSharp-Keyword-break) · [日本語](JA-CSharp-Keyword-break) · [한국어](KO-CSharp-Keyword-break)

# C#: `break`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Завершує найближчий цикл або switch. Не завершує весь метод.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 5; i++)
{
    if (i == 2) break;
    System.Console.WriteLine(i);
}
```

Результат:

```text
0
1
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
break;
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
        foreach (int value in new[] { 1, 3, 7, 9 }) { if (value > 5) break; Console.WriteLine(value); }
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
        int state = 2;
        switch (state) { case 1: Console.WriteLine("A"); break; case 2: Console.WriteLine("B"); break; }
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-break-statement).

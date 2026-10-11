[Українська](CSharp-Keyword-do) · [Русский](RU-CSharp-Keyword-do) · [English](EN-CSharp-Keyword-do) · [Deutsch](DE-CSharp-Keyword-do) · [Français](FR-CSharp-Keyword-do) · [Italiano](IT-CSharp-Keyword-do) · [Español](ES-CSharp-Keyword-do) · [繁體中文](ZH-TW-CSharp-Keyword-do) · [日本語](JA-CSharp-Keyword-do) · [한국어](KO-CSharp-Keyword-do)

# C#: `do`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Виконує тіло циклу перед перевіркою умови, отже щонайменше один раз.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 5;
do { System.Console.WriteLine(count); } while (count < 0);
```

Результат:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
do { ... } while (condition);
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
        int count = 0;
        do { Console.WriteLine(count++); } while (count < 3);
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
        int value = 20;
        do { value /= 2; Console.WriteLine(value); } while (value > 3);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-do-statement).

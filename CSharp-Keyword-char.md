[Українська](CSharp-Keyword-char) · [Русский](RU-CSharp-Keyword-char) · [English](EN-CSharp-Keyword-char) · [Deutsch](DE-CSharp-Keyword-char) · [Français](FR-CSharp-Keyword-char) · [Italiano](IT-CSharp-Keyword-char) · [Español](ES-CSharp-Keyword-char) · [繁體中文](ZH-TW-CSharp-Keyword-char) · [日本語](JA-CSharp-Keyword-char) · [한국어](KO-CSharp-Keyword-char)

# C#: `char`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Один 16-бітовий кодовий елемент UTF-16. Символ записують в одинарних лапках; один Unicode-символ може складатися з кількох елементів.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
char letter = 'A';
System.Console.WriteLine((int)letter);
```

Результат:

```text
65
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
char letter = 'A';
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
        char letter = 'A';
        Console.WriteLine(char.ToLowerInvariant(letter));
        Console.WriteLine((int)letter);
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
        char[] letters = ['a', '7', 'Я'];
        foreach (char letter in letters) Console.WriteLine($"{letter}: {char.IsLetter(letter)}");
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/char).

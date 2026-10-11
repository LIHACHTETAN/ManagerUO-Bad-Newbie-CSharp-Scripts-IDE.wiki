[Українська](CSharp-Keyword-extension) · [Русский](RU-CSharp-Keyword-extension) · [English](EN-CSharp-Keyword-extension) · [Deutsch](DE-CSharp-Keyword-extension) · [Français](FR-CSharp-Keyword-extension) · [Italiano](IT-CSharp-Keyword-extension) · [Español](ES-CSharp-Keyword-extension) · [繁體中文](ZH-TW-CSharp-Keyword-extension) · [日本語](JA-CSharp-Keyword-extension) · [한국어](KO-CSharp-Keyword-extension)

# C#: `extension`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Оголошує блок розширень: методи, властивості та інші підтримувані члени для існуючого типу.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine("ore".Size);
static class TextTools
{
    extension(string text) { public int Size => text.Length; }
}
```

Результат:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
extension(Type receiver) { public ReturnType Member ... }
```

Форма extension block додана в C# 14. Класичний метод розширення з this-параметром також залишається чинним.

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
        Console.WriteLine("ore".Size);
    }
}
public static class TextTools { extension(string text) { public int Size => text.Length; } }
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
        Console.WriteLine((12).IsEven());
    }
}
public static class NumberTools { extension(int value) { public bool IsEven() => value % 2 == 0; } }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extension).

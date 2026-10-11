[Українська](CSharp-Keyword-readonly) · [Русский](RU-CSharp-Keyword-readonly) · [English](EN-CSharp-Keyword-readonly) · [Deutsch](DE-CSharp-Keyword-readonly) · [Français](FR-CSharp-Keyword-readonly) · [Italiano](IT-CSharp-Keyword-readonly) · [Español](ES-CSharp-Keyword-readonly) · [繁體中文](ZH-TW-CSharp-Keyword-readonly) · [日本語](JA-CSharp-Keyword-readonly) · [한국어](KO-CSharp-Keyword-readonly)

# C#: `readonly`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Забороняє заміну поля після ініціалізації або конструктора; також описує незмінні структури та доступ до ref-посилання лише для читання.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item(7).Count);
class Item { public readonly int Count; public Item(int count) { Count = count; } }
```

Результат:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
readonly Type field; / readonly struct Type / ref readonly Type
```

readonly-посилання на список не робить елементи списку незмінними. Для const значення повинне бути відомим під час компіляції.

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
        Settings settings = new("profile");
        Console.WriteLine(settings.Name);
    }
}
public class Settings(string name) { public readonly string Name = name; }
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
        Position position = new(2, 3);
        Console.WriteLine(position.Sum);
    }
}
public readonly struct Position(int x, int y) { public int X { get; } = x; public int Y { get; } = y; public int Sum => X + Y; }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly).

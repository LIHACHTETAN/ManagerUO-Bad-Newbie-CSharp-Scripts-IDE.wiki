[Українська](CSharp-Keyword-field) · [Русский](RU-CSharp-Keyword-field) · [English](EN-CSharp-Keyword-field) · [Deutsch](DE-CSharp-Keyword-field) · [Français](FR-CSharp-Keyword-field) · [Italiano](IT-CSharp-Keyword-field) · [Español](ES-CSharp-Keyword-field) · [繁體中文](ZH-TW-CSharp-Keyword-field) · [日本語](JA-CSharp-Keyword-field) · [한국어](KO-CSharp-Keyword-field)

# C#: `field`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Звертається до автоматично створеного поля властивості всередині її аксесора. Дає змогу поєднати автоматичне зберігання з перевіркою.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item();
item.Count = -2;
System.Console.WriteLine(item.Count);
class Item { public int Count { get; set => field = System.Math.Max(0, value); } }
```

Результат:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
public int Count { get; set => field = Math.Max(0, value); }
```

Синтаксис C# 14. Ідентифікатор @field може позначати власний член із таким самим ім’ям.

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
        Meter meter = new() { Count = -3 };
        Console.WriteLine(meter.Count);
    }
}
public class Meter { public int Count { get; set => field = Math.Max(0, value); } }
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
        Profile profile = new() { Name = " archer " };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public string Name { get => field ?? ""; set => field = value.Trim(); } }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/field).

[Українська](CSharp-Keyword-notnull) · [Русский](RU-CSharp-Keyword-notnull) · [English](EN-CSharp-Keyword-notnull) · [Deutsch](DE-CSharp-Keyword-notnull) · [Français](FR-CSharp-Keyword-notnull) · [Italiano](IT-CSharp-Keyword-notnull) · [Español](ES-CSharp-Keyword-notnull) · [繁體中文](ZH-TW-CSharp-Keyword-notnull) · [日本語](JA-CSharp-Keyword-notnull) · [한국어](KO-CSharp-Keyword-notnull)

# C#: `notnull`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Generic-ограничение для типа, который должен быть non-nullable. Нарушения оцениваются nullable анализом, а не автоматическим runtime исключением.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Echo<T>(T value) where T : notnull => value;
System.Console.WriteLine(Echo("ore"));
```

Результат:

```text
ore
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
where T : notnull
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
        Console.WriteLine(Values.Identity("ore"));
    }
}
public static class Values { public static T Identity<T>(T value) where T : notnull => value; }
```

## Пример 2: другая практическая форма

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
        Storage<int> storage = new();
        storage.Put(1, "ore");
        Console.WriteLine(storage.Get(1));
    }
}
public class Storage<TKey> where TKey : notnull { private readonly Dictionary<TKey, string> values = new(); public void Put(TKey key, string value) { values[key] = value; } public string Get(TKey key) => values[key]; }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters#notnull-constraint).

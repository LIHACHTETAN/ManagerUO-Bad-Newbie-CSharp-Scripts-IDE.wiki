[Українська](CSharp-Keyword-when-filter-condition) · [Русский](RU-CSharp-Keyword-when-filter-condition) · [English](EN-CSharp-Keyword-when-filter-condition) · [Deutsch](DE-CSharp-Keyword-when-filter-condition) · [Français](FR-CSharp-Keyword-when-filter-condition) · [Italiano](IT-CSharp-Keyword-when-filter-condition) · [Español](ES-CSharp-Keyword-when-filter-condition) · [繁體中文](ZH-TW-CSharp-Keyword-when-filter-condition) · [日本語](JA-CSharp-Keyword-when-filter-condition) · [한국어](KO-CSharp-Keyword-when-filter-condition)

# C#: `when` — условие фильтра

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Фильтрует исключение catch или добавляет условие к ветке pattern matching.

## Синтаксис

```csharp
catch (Exception e) when (condition) / case pattern when condition:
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
        try { throw new ArgumentException("sample", "count"); }
        catch (ArgumentException error) when (error.ParamName == "count") { Console.WriteLine("Handled count"); }
    }
}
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
        object value = 20;
        switch (value) { case int number when number > 10: Console.WriteLine("Large"); break; case int: Console.WriteLine("Small"); break; }
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/when).

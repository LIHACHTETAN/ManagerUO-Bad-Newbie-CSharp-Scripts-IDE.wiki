[Українська](CSharp-Directive-Line) · [Русский](RU-CSharp-Directive-Line) · [English](EN-CSharp-Directive-Line) · [Deutsch](DE-CSharp-Directive-Line) · [Français](FR-CSharp-Directive-Line) · [Italiano](IT-CSharp-Directive-Line) · [Español](ES-CSharp-Directive-Line) · [繁體中文](ZH-TW-CSharp-Directive-Line) · [日本語](JA-CSharp-Directive-Line) · [한국어](KO-CSharp-Directive-Line)

# Отображение исходных позиций

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Изменение номера строки и имя файла в диагностике или скрытие участка от отладчика. Не изменяет выполняемые действия.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#line 100 "Original.cs"
System.Console.WriteLine("Mapped");
#line default
```

Результат:

```text
Mapped
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
#line number "file" / #line hidden / #line default
```

## Приклад 1

```csharp
#line 100 "Original.cs"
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
        Console.WriteLine("Mapped");
    }
}
```

## Приклад 2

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
        #line hidden
        int value = 3;
        #line default
        Console.WriteLine(value);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).

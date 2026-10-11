[Українська](CSharp-Keyword-extern) · [Русский](RU-CSharp-Keyword-extern) · [English](EN-CSharp-Keyword-extern) · [Deutsch](DE-CSharp-Keyword-extern) · [Français](FR-CSharp-Keyword-extern) · [Italiano](IT-CSharp-Keyword-extern) · [Español](ES-CSharp-Keyword-extern) · [繁體中文](ZH-TW-CSharp-Keyword-extern) · [日本語](JA-CSharp-Keyword-extern) · [한국어](KO-CSharp-Keyword-extern)

# C#: `extern`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Объявляет член, реализуемый вне C#-кода; типично для native interop через DllImport. extern alias задает внешний assembly-псевдоним.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
class NativeMethods
{
    [System.Runtime.InteropServices.DllImport("kernel32.dll")]
    public static extern uint GetCurrentProcessId();
}
```

Только объявление: код компилируется как библиотека; для запуска нужен вызов из Main.

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
[DllImport(...)] public static extern ReturnType Method(...);
```

Эти два native примера предназначены для Windows. Название библиотеки, ABI и доступность функции зависят от платформы; компиляция сама не проверяет их наличие.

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
        Console.WriteLine(Native.GetCurrentProcessId());
    }
}
public static class Native { [DllImport("kernel32.dll")] public static extern uint GetCurrentProcessId(); }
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
        Console.WriteLine(Native.GetTickCount64());
    }
}
public static class Native { [DllImport("kernel32.dll")] public static extern ulong GetTickCount64(); }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extern).

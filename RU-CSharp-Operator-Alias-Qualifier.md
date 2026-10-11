[Українська](CSharp-Operator-Alias-Qualifier) · [Русский](RU-CSharp-Operator-Alias-Qualifier) · [English](EN-CSharp-Operator-Alias-Qualifier) · [Deutsch](DE-CSharp-Operator-Alias-Qualifier) · [Français](FR-CSharp-Operator-Alias-Qualifier) · [Italiano](IT-CSharp-Operator-Alias-Qualifier) · [Español](ES-CSharp-Operator-Alias-Qualifier) · [繁體中文](ZH-TW-CSharp-Operator-Alias-Qualifier) · [日本語](JA-CSharp-Operator-Alias-Qualifier) · [한국어](KO-CSharp-Operator-Alias-Qualifier)

# Квалификатор псевдонима

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Обращается к namespace через глобальный или определенный или. extern alias может отличать одноименные типы в разных сборниках.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
global::System.Console.WriteLine("Ready");
```

Результат:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
global::Namespace.Type / alias::Type
```

## Приклад 1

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
        global::System.Console.WriteLine(typeof(global::System.String).Name);
    }
}
```

## Приклад 2

```csharp
using Core = System;
public static class Program { public static void Main() { Core::Console.WriteLine(Core::Math.Abs(-4)); } }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/namespace-alias-qualifier).

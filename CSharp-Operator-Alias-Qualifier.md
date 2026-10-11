[Українська](CSharp-Operator-Alias-Qualifier) · [Русский](RU-CSharp-Operator-Alias-Qualifier) · [English](EN-CSharp-Operator-Alias-Qualifier) · [Deutsch](DE-CSharp-Operator-Alias-Qualifier) · [Français](FR-CSharp-Operator-Alias-Qualifier) · [Italiano](IT-CSharp-Operator-Alias-Qualifier) · [Español](ES-CSharp-Operator-Alias-Qualifier) · [繁體中文](ZH-TW-CSharp-Operator-Alias-Qualifier) · [日本語](JA-CSharp-Operator-Alias-Qualifier) · [한국어](KO-CSharp-Operator-Alias-Qualifier)

# Кваліфікатор псевдоніма

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Звертається до namespace через глобальний або визначений alias. extern alias може відрізняти однойменні типи у різних збірках.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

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

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/namespace-alias-qualifier).

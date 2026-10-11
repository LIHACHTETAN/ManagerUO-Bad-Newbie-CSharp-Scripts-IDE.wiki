[Українська](CSharp-Operator-Pointer) · [Русский](RU-CSharp-Operator-Pointer) · [English](EN-CSharp-Operator-Pointer) · [Deutsch](DE-CSharp-Operator-Pointer) · [Français](FR-CSharp-Operator-Pointer) · [Italiano](IT-CSharp-Operator-Pointer) · [Español](ES-CSharp-Operator-Pointer) · [繁體中文](ZH-TW-CSharp-Operator-Pointer) · [日本語](JA-CSharp-Operator-Pointer) · [한국어](KO-CSharp-Operator-Pointer)

# Операции с указателями

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

& получает адрес, * разименовывает указатель, -> обращается к члену pointer-цели. Требует unsafe и соблюдение времени жизни памяти.

## Синтаксис

```csharp
Type* pointer = &value; / *pointer / pointer->Member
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
        unsafe { int value = 3; int* pointer = &value; *pointer = 9; Console.WriteLine(value); }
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
        unsafe { Point value = new() { X = 2 }; Point* pointer = &value; pointer->X += 5; Console.WriteLine(value.X); }
    }
}
public struct Point { public int X; }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/pointer-related-operators).

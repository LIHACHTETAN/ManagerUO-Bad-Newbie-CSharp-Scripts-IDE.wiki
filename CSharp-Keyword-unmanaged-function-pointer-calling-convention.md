[Українська](CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Русский](RU-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [English](EN-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Deutsch](DE-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Français](FR-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Italiano](IT-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Español](ES-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [繁體中文](ZH-TW-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [日本語](JA-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [한국어](KO-CSharp-Keyword-unmanaged-function-pointer-calling-convention)

# C#: `unmanaged` — угода виклику function pointer

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

unmanaged у типі delegate* задає некеровану угоду виклику. Без списку використовується угода платформи; у квадратних дужках можна явно вказати Cdecl. Статичний C#-метод із UnmanagedCallersOnly викликають через сумісний некерований вказівник, а не звичайним керованим викликом. Проєкт дозволяє unsafe-блоки.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
unsafe
{
    delegate* unmanaged[Cdecl]<int, int> twice = &Tools.Twice;
    System.Console.WriteLine(twice(4));
}
static class Tools { [System.Runtime.InteropServices.UnmanagedCallersOnly(CallConvs = new[] { typeof(System.Runtime.CompilerServices.CallConvCdecl) })] public static int Twice(int value) => value * 2; }
```

У проєкті ввімкніть `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`. Покажчик чинний лише в показаній області.

Результат:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
delegate* unmanaged<int, int> operation = &Transform;
delegate* unmanaged[Cdecl]<int, int> callback = &TransformCdecl;
```

## Виклик із некерованою угодою платформи

Файл `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

</Project>
```

Файл `Program.cs`:

```csharp
using System;
using System.Runtime.InteropServices;

internal static unsafe class Program
{
    public static void Main()
    {
        delegate* unmanaged<int, int> doubleValue = &DoubleValue;
        Console.WriteLine(doubleValue(12));
    }
    [UnmanagedCallersOnly]
    private static int DoubleValue(int value) => value * 2;
}
```

Результат:

```text
24
```

## Callback із явно заданою угодою Cdecl

Файл `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

</Project>
```

Файл `Program.cs`:

```csharp
using System;
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;

internal static unsafe class Program
{
    public static void Main()
    {
        delegate* unmanaged[Cdecl]<int, int, int> callback = &Difference;
        int result = InvokeCallback(callback, 14, 5);
        Console.WriteLine(result);
    }
    private static int InvokeCallback(delegate* unmanaged[Cdecl]<int, int, int> callback,
        int left, int right) => callback(left, right);
    [UnmanagedCallersOnly(CallConvs = new[] { typeof(CallConvCdecl) })]
    private static int Difference(int left, int right) => left - right;
}
```

Результат:

```text
9
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code#function-pointers).

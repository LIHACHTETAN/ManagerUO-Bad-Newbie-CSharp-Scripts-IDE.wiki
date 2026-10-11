[Українська](CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Русский](RU-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [English](EN-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Deutsch](DE-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Français](FR-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Italiano](IT-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Español](ES-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [繁體中文](ZH-TW-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [日本語](JA-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [한국어](KO-CSharp-Keyword-unmanaged-function-pointer-calling-convention)

# C#: `unmanaged` — угода виклику function pointer

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

unmanaged в типе delegate* задает неуправляемое соглашение вызова. Без списка используется сделка платформы; в квадратных скобках можно явно указать Cdecl. Статический C#-метод с UnmanagedCallersOnly вызывают через совместимый неуправляемый указатель, а не обычным управляемым вызовом. Проект разрешает unsafe-блоки.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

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

В проекте включите `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`. Указатель действителен только в показанной области.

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

## Вызов с неуправляемым соглашением платформы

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

## Callback с явно заданным соглашением Cdecl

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

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code#function-pointers).

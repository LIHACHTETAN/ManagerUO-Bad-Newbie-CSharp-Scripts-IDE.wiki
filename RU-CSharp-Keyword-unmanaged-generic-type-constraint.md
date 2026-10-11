[Українська](CSharp-Keyword-unmanaged-generic-type-constraint) · [Русский](RU-CSharp-Keyword-unmanaged-generic-type-constraint) · [English](EN-CSharp-Keyword-unmanaged-generic-type-constraint) · [Deutsch](DE-CSharp-Keyword-unmanaged-generic-type-constraint) · [Français](FR-CSharp-Keyword-unmanaged-generic-type-constraint) · [Italiano](IT-CSharp-Keyword-unmanaged-generic-type-constraint) · [Español](ES-CSharp-Keyword-unmanaged-generic-type-constraint) · [繁體中文](ZH-TW-CSharp-Keyword-unmanaged-generic-type-constraint) · [日本語](JA-CSharp-Keyword-unmanaged-generic-type-constraint) · [한국어](KO-CSharp-Keyword-unmanaged-generic-type-constraint)

# C#: `unmanaged` — обмеження параметра типу

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Ограничение where T : unmanaged разрешает только типы значений без управляемых ссылок в их составе. Оно позволяет использовать sizeof(T) и T* в разрешенном unsafe-контексте. Это ограничение типа, а не сделка вызова функции. Его не совмещают с отдельными struct или new().






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Size<T>() where T : unmanaged
{
    unsafe { return sizeof(T); }
}
System.Console.WriteLine(Size<int>());
```

Результат:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
static int ByteSize<T>() where T : unmanaged;
static void Swap<T>(T* left, T* right) where T : unmanaged;
```

## Размер простого типа и структуры без ссылок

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

public struct GridPoint { public int X; public int Y; }
internal static unsafe class Program
{
    public static void Main()
    {
        Console.WriteLine(ByteSize<int>());
        Console.WriteLine(ByteSize<GridPoint>());
    }
    private static int ByteSize<T>() where T : unmanaged => sizeof(T);
}
```

Результат:

```text
4
8
```

## Обобщенный обмен значениями через указатели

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

internal static unsafe class Program
{
    public static void Main()
    {
        int left = 10;
        int right = 25;
        Swap(&left, &right);
        Console.WriteLine($"{left},{right}");
    }
    private static void Swap<T>(T* left, T* right) where T : unmanaged
    {
        T temporary = *left;
        *left = *right;
        *right = temporary;
    }
}
```

Результат:

```text
25,10
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters#unmanaged-constraint).

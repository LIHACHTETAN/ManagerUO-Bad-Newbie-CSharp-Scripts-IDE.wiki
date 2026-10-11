[Українська](CSharp-Keyword-managed-function-pointer-calling-convention) · [Русский](RU-CSharp-Keyword-managed-function-pointer-calling-convention) · [English](EN-CSharp-Keyword-managed-function-pointer-calling-convention) · [Deutsch](DE-CSharp-Keyword-managed-function-pointer-calling-convention) · [Français](FR-CSharp-Keyword-managed-function-pointer-calling-convention) · [Italiano](IT-CSharp-Keyword-managed-function-pointer-calling-convention) · [Español](ES-CSharp-Keyword-managed-function-pointer-calling-convention) · [繁體中文](ZH-TW-CSharp-Keyword-managed-function-pointer-calling-convention) · [日本語](JA-CSharp-Keyword-managed-function-pointer-calling-convention) · [한국어](KO-CSharp-Keyword-managed-function-pointer-calling-convention)

# C#: `managed` — угода виклику function pointer

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

managed у типі delegate* задає керовану угоду виклику; це також варіант за замовчуванням. Адресу отримують оператором & від статичного методу. Оголошення та виклик вказівника виконують у контексті unsafe; проєкт має дозволяти unsafe-блоки. Вказівник на функцію не є об’єктом делегата.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
unsafe
{
    delegate* managed<int, int> twice = &Twice;
    System.Console.WriteLine(twice(4));
}
static int Twice(int value) => value * 2;
```

У проєкті ввімкніть `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`. Покажчик чинний лише в показаній області.

Результат:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
delegate* managed<int, int> operation = &Transform;
```

## Адреса статичного методу для обчислення квадрата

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
        delegate* managed<int, int> square = &Square;
        Console.WriteLine(square(7));
    }
    private static int Square(int value) => value * value;
}
```

Результат:

```text
49
```

## Передавання вибраної операції іншому методу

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
        delegate* managed<int, int, int> combine = &Add;
        Console.WriteLine(Apply(combine, 8, 3));
        combine = &Subtract;
        Console.WriteLine(Apply(combine, 8, 3));
    }
    private static int Apply(delegate* managed<int, int, int> operation, int left, int right)
        => operation(left, right);
    private static int Add(int left, int right) => left + right;
    private static int Subtract(int left, int right) => left - right;
}
```

Результат:

```text
11
5
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code#function-pointers).

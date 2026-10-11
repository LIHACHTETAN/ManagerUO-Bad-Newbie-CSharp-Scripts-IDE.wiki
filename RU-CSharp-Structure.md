[Українська](CSharp-Structure) · [Русский](RU-CSharp-Structure) · [English](EN-CSharp-Structure) · [Deutsch](DE-CSharp-Structure) · [Français](FR-CSharp-Structure) · [Italiano](IT-CSharp-Structure) · [Español](ES-CSharp-Structure) · [繁體中文](ZH-TW-CSharp-Structure) · [日本語](JA-CSharp-Structure) · [한국어](KO-CSharp-Structure)

# Структура программы и скрипта

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

C#-программа состоит из объявлений типов, методов, выражений и операторов. `using` подключает пространство имён; `namespace` организует типы; класс хранит данные и поведение. Код метода располагается внутри `{ }`, обычные операторы заканчиваются `;`.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.csx)

Сохраните этот пример отдельно как `Example.csx`. Запускайте его независимо от остальных примеров страницы.

`Example.csx`:

```csharp
UO.Print("Ready");
await WaitAsync(10);
UO.Print("Done");
```

Результат:

```text
Ready
Done
```

### Простой пример (Program.cs + Minimal.csproj)

Сохраните этот пример отдельно как `Program.cs`. Запускайте его независимо от остальных примеров страницы.

`Program.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine("Ready");
```

`Minimal.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <EnableDefaultCompileItems>false</EnableDefaultCompileItems>
  </PropertyGroup>
  <ItemGroup><Compile Include="Program.cs" /></ItemGroup>
</Project>
```

```powershell
dotnet run --project Minimal.csproj
```

Результат (Minimal.csproj):

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Простой сценарий .csx

Встроенный сценарий получает `UO`, `Args`, `Cancellation` и `WaitAsync`. Операторы выполняются сверху вниз. Класс `Program` не нужен.

```csharp
string message = "Script started";
UO.Print(message);
await WaitAsync(100);
UO.Print($"X={UO.GetX()}, Y={UO.GetY()}");
```

## Сценарий с собственными функциями

Объявление функции само её не запускает. Вызов `ReportPosition()` выполняет её тело.

```csharp
void ReportPosition()
{
    int x = UO.GetX();
    int y = UO.GetY();
    UO.Print($"Position: {x}, {y}");
}

ReportPosition();
await WaitAsync(100);
ReportPosition();
```

## Обычная программа .cs

В обычном проекте точкой входа служит `Main` или верхнеуровневый код. Пространства имён, несколько файлов и собственные библиотеки оформляются как стандартный C#-проект.

```csharp
// PROJECT-EXAMPLE
using System;

namespace UserTools;

internal static class Program
{
    private static int Main(string[] args)
    {
        Console.WriteLine(args.Length > 0 ? args[0] : "Ready");
        return 0;
    }
}
```

## Файл проекта

`.csproj` описывает целевую платформу, исходники, зависимости и параметры компиляции. `.cs` хранит код. `.csx` обозначает сценарий для скриптового запуска. Изменение расширения не меняет автоматически структуру или точку входа программы.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

Типичная структура: `MyScript.csproj`, `Program.cs`, `Models/`, `Services/`. В небольшом сценарии достаточно одного `.csx`. В классе игровой API передаётся явно через параметр или поле; произвольный обычный проект не получает глобальный `UO` сам по себе.

Официальная документация: [Структура программы и скрипта — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).

<!-- CSharp-ENTRY-START -->
В обычном `.cs` или `.csproj` точка входа `Main` или код верхнего уровня имеет приоритет, даже если сборка также содержит `ICSharpScript`. Если исполняемой точки входа нет, нужен один открытый, не абстрактный класс `ICSharpScript` с открытым конструктором без параметров. Игровой API в обычном коде доступен через переданный контекст или `CSharpScriptContext.Current`, а не через необъявленную глобальную переменную `UO`.
<!-- CSharp-ENTRY-END -->

[Українська](CSharp-Directive-Reference) · [Русский](RU-CSharp-Directive-Reference) · [English](EN-CSharp-Directive-Reference) · [Deutsch](DE-CSharp-Directive-Reference) · [Français](FR-CSharp-Directive-Reference) · [Italiano](IT-CSharp-Directive-Reference) · [Español](ES-CSharp-Directive-Reference) · [繁體中文](ZH-TW-CSharp-Directive-Reference) · [日本語](JA-CSharp-Directive-Reference) · [한국어](KO-CSharp-Directive-Reference)

# Подключение сборки к .csx

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Скриптовая директива добавляет готовый managed-сборник для компиляции сценария. Библиотека должна существовать по указанному пути.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.csx)

Сохраните этот пример отдельно как `Example.csx`. Запускайте его независимо от остальных примеров страницы.

`Example.csx`:

```csharp
#r "Library.dll"
UO.Print(Demo.Number.Value.ToString());
```

`Library.cs`:

```csharp
// PROJECT-EXAMPLE
namespace Demo; public static class Number { public static int Value => 7; }
```

`Library.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework><EnableDefaultCompileItems>false</EnableDefaultCompileItems></PropertyGroup><ItemGroup><Compile Include="Library.cs" /></ItemGroup></Project>
```

```powershell
dotnet build Library.csproj -o .
```

Результат:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
#r "path/Library.dll"
```

Сначала храните приведенные файлы библиотеки и выполните dotnet build для ее .csproj. Пути #r приведены для Debug/net10.0. Для NuGet или набора зависимостей удобнее сразу использовать сценарий .csproj с PackageReference.

## Библиотека математических функций

```csharp
#r "ApiLibrary/bin/Debug/net10.0/ApiLibrary.dll"
UO.Print(Demo.Tools.Double(4).ToString());
```

Файл `ApiLibrary/ApiLibrary.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Файл `ApiLibrary/Tools.cs`:

```csharp
namespace Demo; public static class Tools { public static int Double(int value) => value * 2; }
```

## Библиотека собственных моделей

```csharp
#r "Models/bin/Debug/net10.0/Models.dll"
Demo.Point point = new(2, 3);
UO.Print((point.X + point.Y).ToString());
```

Файл `Models/Models.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Файл `Models/Point.cs`:

```csharp
namespace Demo; public readonly record struct Point(int X, int Y);
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).

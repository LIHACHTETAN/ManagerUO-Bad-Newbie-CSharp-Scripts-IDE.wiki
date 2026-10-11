[Українська](CSharp-Structure) · [Русский](RU-CSharp-Structure) · [English](EN-CSharp-Structure) · [Deutsch](DE-CSharp-Structure) · [Français](FR-CSharp-Structure) · [Italiano](IT-CSharp-Structure) · [Español](ES-CSharp-Structure) · [繁體中文](ZH-TW-CSharp-Structure) · [日本語](JA-CSharp-Structure) · [한국어](KO-CSharp-Structure)

# Структура програми та скрипта

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

C#-програма складається з оголошень типів, методів, виразів та операторів. `using` підключає простір імен; `namespace` організує типи; клас зберігає дані та поведінку. Код методу розташовується всередині `{ }`, звичайні оператори закінчуються `;`.

## Простий сценарій .csx

Вбудований сценарій отримує `UO`, `Args`, ?`Cancellation`? і ?`WaitAsync`? Оператори виконуються зверху донизу. Клас `Program` не потрібний.

```csharp
string message = "Script started";
UO.Print(message);
await WaitAsync(100);
UO.Print($"X={UO.GetX()}, Y={UO.GetY()}");
```

## Сценарій із власними функціями

Оголошення функції саме її не запускає. Виклик `ReportPosition()` виконує її тіло.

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

## Звичайна програма .cs

У звичайному проекті точкою входу служить `Main` або верхньорівневий код. Простір імен, кілька файлів та власні бібліотеки оформлюються як стандартний C#-проект.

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

## Файл проекту

`.csproj` описує цільову платформу, вихідники, залежності та параметри компіляції. `.cs` зберігає код. `.csx` означає сценарій для скриптового запуску. Зміна розширення автоматично не змінює структуру або точку входу програми.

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

Типова структура: "`MyScript.csproj`", "`Program.cs`", "`Models/`", "`Services/`". У невеликому сценарії достатньо одного `.csx`. У класі ігровий API передається явно через параметр чи поле; довільний звичайний проект не отримує глобальний `UO` сам собою.

Офіційна документація: [Структура програми та скрипта - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).

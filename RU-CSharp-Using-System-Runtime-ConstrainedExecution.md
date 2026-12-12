[Українська](CSharp-Using-System-Runtime-ConstrainedExecution) · [Русский](RU-CSharp-Using-System-Runtime-ConstrainedExecution) · [English](EN-CSharp-Using-System-Runtime-ConstrainedExecution) · [Deutsch](DE-CSharp-Using-System-Runtime-ConstrainedExecution) · [Français](FR-CSharp-Using-System-Runtime-ConstrainedExecution) · [Italiano](IT-CSharp-Using-System-Runtime-ConstrainedExecution) · [Español](ES-CSharp-Using-System-Runtime-ConstrainedExecution) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-ConstrainedExecution) · [日本語](JA-CSharp-Using-System-Runtime-ConstrainedExecution) · [한국어](KO-CSharp-Using-System-Runtime-ConstrainedExecution)

# `using System.Runtime.ConstrainedExecution;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Устаревшие контракты надёжности и метки ограниченного выполнения.

Основной тип `Cer`.

## Когда использовать

В коде совместимости проверяйте `Cer` и старые атрибуты надёжности при переносе библиотеки с .NET Framework и сверяйте гарантии целевого рантайма.

## Подключение в движке

- Явная директива `using System.Runtime.ConstrainedExecution;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

## См. также

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)

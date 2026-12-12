[Українська](CSharp-Using-System-Runtime-Versioning) · [Русский](RU-CSharp-Using-System-Runtime-Versioning) · [English](EN-CSharp-Using-System-Runtime-Versioning) · [Deutsch](DE-CSharp-Using-System-Runtime-Versioning) · [Français](FR-CSharp-Using-System-Runtime-Versioning) · [Italiano](IT-CSharp-Using-System-Runtime-Versioning) · [Español](ES-CSharp-Using-System-Runtime-Versioning) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Versioning) · [日本語](JA-CSharp-Using-System-Runtime-Versioning) · [한국어](KO-CSharp-Using-System-Runtime-Versioning)

# `using System.Runtime.Versioning;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Атрибути цільової платформи та вимог сумісності.

Основний тип `TargetFrameworkAttribute`.

## Коли використовувати

Розбирайте рядок через `FrameworkName`, коли інструмент потрібно зіставити з цільовим фреймворком і версією, записаними в метаданих збірки.

## Підключення в рушії

- Явна директива `using System.Runtime.Versioning;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

## Дивіться також

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

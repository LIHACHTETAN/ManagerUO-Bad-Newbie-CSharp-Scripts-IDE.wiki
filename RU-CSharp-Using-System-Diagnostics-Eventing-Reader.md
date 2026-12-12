[Українська](CSharp-Using-System-Diagnostics-Eventing-Reader) · [Русский](RU-CSharp-Using-System-Diagnostics-Eventing-Reader) · [English](EN-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Français](FR-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Italiano](IT-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Español](ES-CSharp-Using-System-Diagnostics-Eventing-Reader) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Eventing-Reader) · [日本語](JA-CSharp-Using-System-Diagnostics-Eventing-Reader) · [한국어](KO-CSharp-Using-System-Diagnostics-Eventing-Reader)

# `using System.Diagnostics.Eventing.Reader;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Читатели, запросы и метаданные журналов событий Windows.

Основной тип `PathType`.

## Когда использовать

Выбор между файлом и именованным журналом для диагностического запроса. Для чтения нужны Windows и библиотека EventLog.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Diagnostics.Eventing.Reader;`
- Сборки `System.Diagnostics.EventLog.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.EventLog.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

## См. также

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`

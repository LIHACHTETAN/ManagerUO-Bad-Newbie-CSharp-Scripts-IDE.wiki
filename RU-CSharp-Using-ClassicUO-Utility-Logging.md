[Українська](CSharp-Using-ClassicUO-Utility-Logging) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Logging) · [English](EN-CSharp-Using-ClassicUO-Utility-Logging) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Logging) · [Français](FR-CSharp-Using-ClassicUO-Utility-Logging) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Logging) · [Español](ES-CSharp-Using-ClassicUO-Utility-Logging) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Logging) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Logging) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Logging)

# `using ClassicUO.Utility.Logging;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Общий журнал клиента и флаги уровней сообщений.

Основной тип `LogTypes`.

## Когда использовать

Составление маски уровней для уже настроенного логирования.

## Подключение в движке

- Явная директива `using ClassicUO.Utility.Logging;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Utility.Logging;

System.Console.WriteLine(typeof(LogTypes).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Utility.Logging;

LogTypes severity = LogTypes.Warning | LogTypes.Error;
Console.WriteLine(severity.HasFlag(LogTypes.Error));
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)

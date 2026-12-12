[Українська](CSharp-Using-ClassicUO-Utility-Platforms) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Platforms) · [English](EN-CSharp-Using-ClassicUO-Utility-Platforms) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Platforms) · [Français](FR-CSharp-Using-ClassicUO-Utility-Platforms) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Platforms) · [Español](ES-CSharp-Using-ClassicUO-Utility-Platforms) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Platforms) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Platforms) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Platforms)

# `using ClassicUO.Utility.Platforms;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Определение платформы и типы системной интеграции клиента.

Основной тип `PlatformHelper`.

## Когда использовать

Выбор функции для конкретной платформы клиента или вывод платформы в локальной диагностике.

## Подключение в движке

- Явная директива `using ClassicUO.Utility.Platforms;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Utility.Platforms;

System.Console.WriteLine(typeof(PlatformHelper).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Utility.Platforms;

Console.WriteLine(PlatformHelper.IsWindows ? "Windows" : "Other platform");
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)

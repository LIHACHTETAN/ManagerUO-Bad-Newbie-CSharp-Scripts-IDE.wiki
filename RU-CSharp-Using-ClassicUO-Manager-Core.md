[Українська](CSharp-Using-ClassicUO-Manager-Core) · [Русский](RU-CSharp-Using-ClassicUO-Manager-Core) · [English](EN-CSharp-Using-ClassicUO-Manager-Core) · [Deutsch](DE-CSharp-Using-ClassicUO-Manager-Core) · [Français](FR-CSharp-Using-ClassicUO-Manager-Core) · [Italiano](IT-CSharp-Using-ClassicUO-Manager-Core) · [Español](ES-CSharp-Using-ClassicUO-Manager-Core) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Manager-Core) · [日本語](JA-CSharp-Using-ClassicUO-Manager-Core) · [한국어](KO-CSharp-Using-ClassicUO-Manager-Core)

# `using ClassicUO.Manager.Core;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Данные и сервисы профилей, координации сеансов и диагностики Manager.

Основной тип `ManagerBuildInfo`.

## Когда использовать

Чтение версии продукта в интеграционной диагностике и работа с моделями в тестах.

## Подключение в движке

- Явная директива `using ClassicUO.Manager.Core;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Manager.Core.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Manager.Core;

System.Console.WriteLine(typeof(ManagerBuildInfo).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Manager.Core;

Console.WriteLine(ManagerBuildInfo.DisplayVersion);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)

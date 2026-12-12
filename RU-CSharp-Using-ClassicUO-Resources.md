[Українська](CSharp-Using-ClassicUO-Resources) · [Русский](RU-CSharp-Using-ClassicUO-Resources) · [English](EN-CSharp-Using-ClassicUO-Resources) · [Deutsch](DE-CSharp-Using-ClassicUO-Resources) · [Français](FR-CSharp-Using-ClassicUO-Resources) · [Italiano](IT-CSharp-Using-ClassicUO-Resources) · [Español](ES-CSharp-Using-ClassicUO-Resources) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Resources) · [日本語](JA-CSharp-Using-ClassicUO-Resources) · [한국어](KO-CSharp-Using-ClassicUO-Resources)

# `using ClassicUO.Resources;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Доступ к локализованным подписям и сообщениям клиента.

Основной тип `ResGeneral`.

## Когда использовать

Чтение подписи интерфейса с текущей культурой ресурсов.

## Подключение в движке

- Явная директива `using ClassicUO.Resources;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuo.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Resources;

System.Console.WriteLine(typeof(ResGeneral).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Resources;

Console.WriteLine(ResGeneral.Backpack);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)

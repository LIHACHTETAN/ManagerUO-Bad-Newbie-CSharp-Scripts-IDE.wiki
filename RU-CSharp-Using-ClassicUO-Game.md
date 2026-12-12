[Українська](CSharp-Using-ClassicUO-Game) · [Русский](RU-CSharp-Using-ClassicUO-Game) · [English](EN-CSharp-Using-ClassicUO-Game) · [Deutsch](DE-CSharp-Using-ClassicUO-Game) · [Français](FR-CSharp-Using-ClassicUO-Game) · [Italiano](IT-CSharp-Using-ClassicUO-Game) · [Español](ES-CSharp-Using-ClassicUO-Game) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Game) · [日本語](JA-CSharp-Using-ClassicUO-Game) · [한국어](KO-CSharp-Using-ClassicUO-Game)

# `using ClassicUO.Game;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Открытые типы интеграции с игровым миром. UltimaLive отвечает за динамическую карту.

Основной тип `UltimaLive`.

## Когда использовать

Чтение признака динамической карты для отчёта состояния клиента.

## Подключение в движке

- Явная директива `using ClassicUO.Game;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuo.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Game;

System.Console.WriteLine(typeof(UltimaLive).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Game;

Console.WriteLine(UltimaLive.UltimaLiveActive);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)

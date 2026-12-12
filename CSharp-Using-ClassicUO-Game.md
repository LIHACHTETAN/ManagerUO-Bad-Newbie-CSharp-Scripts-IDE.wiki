[Українська](CSharp-Using-ClassicUO-Game) · [Русский](RU-CSharp-Using-ClassicUO-Game) · [English](EN-CSharp-Using-ClassicUO-Game) · [Deutsch](DE-CSharp-Using-ClassicUO-Game) · [Français](FR-CSharp-Using-ClassicUO-Game) · [Italiano](IT-CSharp-Using-ClassicUO-Game) · [Español](ES-CSharp-Using-ClassicUO-Game) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Game) · [日本語](JA-CSharp-Using-ClassicUO-Game) · [한국어](KO-CSharp-Using-ClassicUO-Game)

# `using ClassicUO.Game;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Відкриті типи інтеграції з ігровим світом. UltimaLive відповідає за динамічну карту.

Основний тип `UltimaLive`.

## Коли використовувати

Читання ознаки динамічної карти для звіту про стан клієнта.

## Підключення в рушії

- Явна директива `using ClassicUO.Game;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `cuo.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Game;

System.Console.WriteLine(typeof(UltimaLive).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Game;

Console.WriteLine(UltimaLive.UltimaLiveActive);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

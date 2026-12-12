[Українська](CSharp-Using-ClassicUO-Game-Managers) · [Русский](RU-CSharp-Using-ClassicUO-Game-Managers) · [English](EN-CSharp-Using-ClassicUO-Game-Managers) · [Deutsch](DE-CSharp-Using-ClassicUO-Game-Managers) · [Français](FR-CSharp-Using-ClassicUO-Game-Managers) · [Italiano](IT-CSharp-Using-ClassicUO-Game-Managers) · [Español](ES-CSharp-Using-ClassicUO-Game-Managers) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Game-Managers) · [日本語](JA-CSharp-Using-ClassicUO-Game-Managers) · [한국어](KO-CSharp-Using-ClassicUO-Game-Managers)

# `using ClassicUO.Game.Managers;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Типи менеджерів клієнта для історії вибору персонажа.

Основний тип `LastCharacterInfo`.

## Коли використовувати

Створення тестового запису про останнього персонажа без запису в профіль.

## Підключення в рушії

- Явна директива `using ClassicUO.Game.Managers;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `cuo.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Game.Managers;

System.Console.WriteLine(typeof(LastCharacterInfo).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Game.Managers;

var entry = new LastCharacterInfo { LastCharacterName = "Test Mage" };
Console.WriteLine(entry.LastCharacterName);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

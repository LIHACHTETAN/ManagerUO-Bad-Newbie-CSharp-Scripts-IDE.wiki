[Українська](CSharp-Using-ClassicUO-Utility-Platforms) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Platforms) · [English](EN-CSharp-Using-ClassicUO-Utility-Platforms) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Platforms) · [Français](FR-CSharp-Using-ClassicUO-Utility-Platforms) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Platforms) · [Español](ES-CSharp-Using-ClassicUO-Utility-Platforms) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Platforms) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Platforms) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Platforms)

# `using ClassicUO.Utility.Platforms;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Визначення платформи й типи системної інтеграції клієнта.

Основний тип `PlatformHelper`.

## Коли використовувати

Вибір функції для певної платформи клієнта або виведення платформи в локальній діагностиці.

## Підключення в рушії

- Явна директива `using ClassicUO.Utility.Platforms;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Utility.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Utility.Platforms;

System.Console.WriteLine(typeof(PlatformHelper).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Utility.Platforms;

Console.WriteLine(PlatformHelper.IsWindows ? "Windows" : "Other platform");
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

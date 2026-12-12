[Українська](CSharp-Using-StbTextEditSharp) · [Русский](RU-CSharp-Using-StbTextEditSharp) · [English](EN-CSharp-Using-StbTextEditSharp) · [Deutsch](DE-CSharp-Using-StbTextEditSharp) · [Français](FR-CSharp-Using-StbTextEditSharp) · [Italiano](IT-CSharp-Using-StbTextEditSharp) · [Español](ES-CSharp-Using-StbTextEditSharp) · [繁體中文](ZH-TW-CSharp-Using-StbTextEditSharp) · [日本語](JA-CSharp-Using-StbTextEditSharp) · [한국어](KO-CSharp-Using-StbTextEditSharp)

# `using StbTextEditSharp;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Стан редагування, курсор, виділення й скасування в текстових полях.

Основний тип `TextEdit`.

## Коли використовувати

Використовуйте `TextEdit` у власному полі введення, коли керування курсором, виділення й скасування змін потрібно відокремити від малювання тексту.

## Підключення в рушії

- Явна директива `using StbTextEditSharp;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Utility.dll`

## Мінімальний приклад · .cs

```csharp
using StbTextEditSharp;

System.Console.WriteLine(typeof(TextEdit).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using StbTextEditSharp;
using System;

Console.WriteLine(typeof(TextEdit).Assembly.GetName().Name);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

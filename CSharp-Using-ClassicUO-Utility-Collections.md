[Українська](CSharp-Using-ClassicUO-Utility-Collections) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Collections) · [English](EN-CSharp-Using-ClassicUO-Utility-Collections) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Collections) · [Français](FR-CSharp-Using-ClassicUO-Utility-Collections) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Collections) · [Español](ES-CSharp-Using-ClassicUO-Utility-Collections) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Collections) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Collections) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Collections)

# `using ClassicUO.Utility.Collections;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Спеціалізовані контейнери клієнта, зокрема двостороння черга й списки з пулу.

Основний тип `Deque<T>`.

## Коли використовувати

Двостороння черга корисна, якщо робота йде з обох кінців списку.

## Підключення в рушії

- Явна директива `using ClassicUO.Utility.Collections;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Utility.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Utility.Collections;

System.Console.WriteLine(typeof(Deque<int>).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Utility.Collections;

var route = new Deque<int>(new[] { 12, 15 });
Console.WriteLine(route.Count);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

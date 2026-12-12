[Українська](CSharp-Using-ClassicUO-Resources) · [Русский](RU-CSharp-Using-ClassicUO-Resources) · [English](EN-CSharp-Using-ClassicUO-Resources) · [Deutsch](DE-CSharp-Using-ClassicUO-Resources) · [Français](FR-CSharp-Using-ClassicUO-Resources) · [Italiano](IT-CSharp-Using-ClassicUO-Resources) · [Español](ES-CSharp-Using-ClassicUO-Resources) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Resources) · [日本語](JA-CSharp-Using-ClassicUO-Resources) · [한국어](KO-CSharp-Using-ClassicUO-Resources)

# `using ClassicUO.Resources;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Доступ до локалізованих підписів і повідомлень клієнта.

Основний тип `ResGeneral`.

## Коли використовувати

Читання підпису інтерфейсу з поточною культурою ресурсів.

## Підключення в рушії

- Явна директива `using ClassicUO.Resources;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `cuo.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Resources;

System.Console.WriteLine(typeof(ResGeneral).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Resources;

Console.WriteLine(ResGeneral.Backpack);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

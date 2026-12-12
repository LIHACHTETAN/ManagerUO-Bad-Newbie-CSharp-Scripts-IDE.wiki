[Українська](CSharp-Using-SDL3) · [Русский](RU-CSharp-Using-SDL3) · [English](EN-CSharp-Using-SDL3) · [Deutsch](DE-CSharp-Using-SDL3) · [Français](FR-CSharp-Using-SDL3) · [Italiano](IT-CSharp-Using-SDL3) · [Español](ES-CSharp-Using-SDL3) · [繁體中文](ZH-TW-CSharp-Using-SDL3) · [日本語](JA-CSharp-Using-SDL3) · [한국어](KO-CSharp-Using-SDL3)

# `using SDL3;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Нативний інтерфейс SDL 3 для графіки та вводу.

Основний тип `SDL`.

## Коли використовувати

Звіряйте тип `SDL` зі збірки SDL 3, коли перевіряєте конфігурацію клієнта для провайдера SDL 3 і сумісність його нативної бібліотеки.

## Підключення в рушії

- Явна директива `using SDL3;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `FNA.dll`

## Мінімальний приклад · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Дивіться також

- [FNA](https://fna-xna.github.io/)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

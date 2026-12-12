[Українська](CSharp-Using-SDL2) · [Русский](RU-CSharp-Using-SDL2) · [English](EN-CSharp-Using-SDL2) · [Deutsch](DE-CSharp-Using-SDL2) · [Français](FR-CSharp-Using-SDL2) · [Italiano](IT-CSharp-Using-SDL2) · [Español](ES-CSharp-Using-SDL2) · [繁體中文](ZH-TW-CSharp-Using-SDL2) · [日本語](JA-CSharp-Using-SDL2) · [한국어](KO-CSharp-Using-SDL2)

# `using SDL2;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Нативний інтерфейс SDL 2 для графіки та вводу.

Основний тип `SDL`.

## Коли використовувати

Звіряйте тип `SDL` зі збірки SDL 2, коли тест графічного клієнта має підтвердити, який прив’язаний нативний провайдер обслуговує вікно й введення.

## Підключення в рушії

- Явна директива `using SDL2;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `FNA.dll`

## Мінімальний приклад · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Дивіться також

- [FNA](https://fna-xna.github.io/)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

[Українська](CSharp-Using-Microsoft-Xna-Framework) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework) · [English](EN-CSharp-Using-Microsoft-Xna-Framework) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework)

# `using Microsoft.Xna.Framework;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Геометрія, кольори, математика й компоненти гри з XNA-сумісної FNA.

Основний тип `Vector2`.

## Коли використовувати

Обчислення відстані або прямокутника малювання без запуску графіки.

## Підключення в рушії

- Явна директива `using Microsoft.Xna.Framework;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `FNA.dll`

## Мінімальний приклад · .cs

```csharp
using Microsoft.Xna.Framework;

System.Console.WriteLine(typeof(Vector2).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using Microsoft.Xna.Framework;

Console.WriteLine(Vector2.Distance(new Vector2(0, 0), new Vector2(3, 4)));
```

## Дивіться також

- [FNA](https://fna-xna.github.io/)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

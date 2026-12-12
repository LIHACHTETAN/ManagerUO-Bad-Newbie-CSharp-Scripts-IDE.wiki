[Українська](CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector)

# `using Microsoft.Xna.Framework.Graphics.PackedVector;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Компактні формати складових вершин і пікселів.

Основний тип `HalfVector2`.

## Коли використовувати

Пакування двох чисел для формату з половинною точністю й перевірка результату після розпакування.

## Підключення в рушії

- Явна директива `using Microsoft.Xna.Framework.Graphics.PackedVector;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `FNA.dll`

## Мінімальний приклад · .cs

```csharp
using Microsoft.Xna.Framework.Graphics.PackedVector;

System.Console.WriteLine(typeof(HalfVector2).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics.PackedVector;

var packed = new HalfVector2(0.5f, 1f);
Console.WriteLine(packed.ToVector2().X);
```

## Дивіться також

- [FNA](https://fna-xna.github.io/)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

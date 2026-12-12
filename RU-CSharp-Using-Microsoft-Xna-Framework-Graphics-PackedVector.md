[Українська](CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector)

# `using Microsoft.Xna.Framework.Graphics.PackedVector;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Компактные форматы составляющих вершин и пикселей.

Основной тип `HalfVector2`.

## Когда использовать

Упаковка двух чисел для формата с половинной точностью и проверка результата после распаковки.

## Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Graphics.PackedVector;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

## Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Graphics.PackedVector;

System.Console.WriteLine(typeof(HalfVector2).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics.PackedVector;

var packed = new HalfVector2(0.5f, 1f);
Console.WriteLine(packed.ToVector2().X);
```

## См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

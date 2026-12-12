[Українська](CSharp-Using-Microsoft-Xna-Framework-Design) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Design) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Design) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Design) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Design) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Design) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Design) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Design) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Design) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Design)

# `using Microsoft.Xna.Framework.Design;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Преобразователи математических типов FNA для редакторов.

Основной тип `Vector2Converter`.

## Когда использовать

Подготовка значения вектора для редактора свойств, который использует TypeConverter.

## Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Design;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

## Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Design;

System.Console.WriteLine(typeof(Vector2Converter).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Design;

var converter = new Vector2Converter();
Console.WriteLine(converter.CanConvertTo(typeof(string)));
```

## См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

[Українська](CSharp-Using-Microsoft-Xna-Framework-Input) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Input) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Input) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Input) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Input) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Input) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Input) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Input) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Input) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Input)

# `using Microsoft.Xna.Framework.Input;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Клавиатура, геймпад, мышь и типы их состояния.

Основной тип `Keys`.

## Когда использовать

Представление выбранной клавиши в модели настроек до опроса устройства.

## Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Input;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

## Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Input;

System.Console.WriteLine(typeof(Keys).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Input;

Keys hotkey = Keys.F5;
Console.WriteLine(hotkey);
```

## См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

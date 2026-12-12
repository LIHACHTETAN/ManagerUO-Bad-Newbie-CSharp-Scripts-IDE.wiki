[Українська](CSharp-Using-MP3Sharp-Support) · [Русский](RU-CSharp-Using-MP3Sharp-Support) · [English](EN-CSharp-Using-MP3Sharp-Support) · [Deutsch](DE-CSharp-Using-MP3Sharp-Support) · [Français](FR-CSharp-Using-MP3Sharp-Support) · [Italiano](IT-CSharp-Using-MP3Sharp-Support) · [Español](ES-CSharp-Using-MP3Sharp-Support) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Support) · [日本語](JA-CSharp-Using-MP3Sharp-Support) · [한국어](KO-CSharp-Using-MP3Sharp-Support)

# `using MP3Sharp.Support;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Служебные средства совместимости декодера MP3.

Основной тип `SupportClass`.

## Когда использовать

Обращайтесь к `SupportClass`, когда сопровождаете портированный код MP3-декодера и разбираете зависимость от его вспомогательного слоя совместимости.

## Подключение в движке

- Явная директива `using MP3Sharp.Support;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

## Короткий пример · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

## См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)

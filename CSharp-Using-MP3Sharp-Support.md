[Українська](CSharp-Using-MP3Sharp-Support) · [Русский](RU-CSharp-Using-MP3Sharp-Support) · [English](EN-CSharp-Using-MP3Sharp-Support) · [Deutsch](DE-CSharp-Using-MP3Sharp-Support) · [Français](FR-CSharp-Using-MP3Sharp-Support) · [Italiano](IT-CSharp-Using-MP3Sharp-Support) · [Español](ES-CSharp-Using-MP3Sharp-Support) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Support) · [日本語](JA-CSharp-Using-MP3Sharp-Support) · [한국어](KO-CSharp-Using-MP3Sharp-Support)

# `using MP3Sharp.Support;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Службові засоби сумісності декодера MP3.

Основний тип `SupportClass`.

## Коли використовувати

Звертайтеся до `SupportClass`, коли супроводжуєте перенесений код декодера MP3 і розбираєте залежність від його допоміжного шару сумісності.

## Підключення в рушії

- Явна директива `using MP3Sharp.Support;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `MP3Sharp.dll`

## Мінімальний приклад · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

## Дивіться також

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

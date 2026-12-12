[Українська](CSharp-Using-StbRectPackSharp) · [Русский](RU-CSharp-Using-StbRectPackSharp) · [English](EN-CSharp-Using-StbRectPackSharp) · [Deutsch](DE-CSharp-Using-StbRectPackSharp) · [Français](FR-CSharp-Using-StbRectPackSharp) · [Italiano](IT-CSharp-Using-StbRectPackSharp) · [Español](ES-CSharp-Using-StbRectPackSharp) · [繁體中文](ZH-TW-CSharp-Using-StbRectPackSharp) · [日本語](JA-CSharp-Using-StbRectPackSharp) · [한국어](KO-CSharp-Using-StbRectPackSharp)

# `using StbRectPackSharp;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Пакування прямокутників в атласи текстур.

Основний тип `Packer`.

## Коли використовувати

Використовуйте `Packer` у графічному коді, коли набір маленьких спрайтів потрібно розмістити прямокутниками в одному атласі текстур.

## Підключення в рушії

- Явна директива `using StbRectPackSharp;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Utility.dll`

## Мінімальний приклад · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

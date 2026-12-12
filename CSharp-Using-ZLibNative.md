[Українська](CSharp-Using-ZLibNative) · [Русский](RU-CSharp-Using-ZLibNative) · [English](EN-CSharp-Using-ZLibNative) · [Deutsch](DE-CSharp-Using-ZLibNative) · [Français](FR-CSharp-Using-ZLibNative) · [Italiano](IT-CSharp-Using-ZLibNative) · [Español](ES-CSharp-Using-ZLibNative) · [繁體中文](ZH-TW-CSharp-Using-ZLibNative) · [日本語](JA-CSharp-Using-ZLibNative) · [한국어](KO-CSharp-Using-ZLibNative)

# `using ZLibNative;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Обгортка zlib для нативної інтеграції рушія.

Основний тип `ZLIBStream`.

## Коли використовувати

Перевіряйте збірку `ZLIBStream`, коли діагностика клієнта має встановити, яку нативну оболонку стиснення завантажено.

## Підключення в рушії

- Явна директива `using ZLibNative;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Utility.dll`

## Мінімальний приклад · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

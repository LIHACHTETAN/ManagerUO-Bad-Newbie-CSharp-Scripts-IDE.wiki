[Українська](CSharp-Using-System-Reflection-Metadata-Ecma335) · [Русский](RU-CSharp-Using-System-Reflection-Metadata-Ecma335) · [English](EN-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Deutsch](DE-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Français](FR-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Italiano](IT-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Español](ES-CSharp-Using-System-Reflection-Metadata-Ecma335) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Metadata-Ecma335) · [日本語](JA-CSharp-Using-System-Reflection-Metadata-Ecma335) · [한국어](KO-CSharp-Using-System-Reflection-Metadata-Ecma335)

# `using System.Reflection.Metadata.Ecma335;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Побудова й розбір таблиць і токенів ECMA-335.

Основний тип `MetadataBuilder`.

## Коли використовувати

Для генератора метаданих .NET використовуйте `MetadataBuilder.GetOrAddString`, щоб отримати посилання на рядок в області рядків для запису таблиці.

## Підключення в рушії

- Явна директива `using System.Reflection.Metadata.Ecma335;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Reflection.Metadata.dll`

## Мінімальний приклад · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

## Дивіться також

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

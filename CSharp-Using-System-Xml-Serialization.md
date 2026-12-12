[Українська](CSharp-Using-System-Xml-Serialization) · [Русский](RU-CSharp-Using-System-Xml-Serialization) · [English](EN-CSharp-Using-System-Xml-Serialization) · [Deutsch](DE-CSharp-Using-System-Xml-Serialization) · [Français](FR-CSharp-Using-System-Xml-Serialization) · [Italiano](IT-CSharp-Using-System-Xml-Serialization) · [Español](ES-CSharp-Using-System-Xml-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Serialization) · [日本語](JA-CSharp-Using-System-Xml-Serialization) · [한국어](KO-CSharp-Using-System-Xml-Serialization)

# `using System.Xml.Serialization;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Перетворення відкритих властивостей об’єктів на елементи й атрибути XML.

Основний тип `XmlSerializer`.

## Коли використовувати

Використовуйте `XmlSerializer`, коли узгоджений із клієнтом XML має утворюватися з публічних членів об’єкта або простого типу.

## Підключення в рушії

- Явна директива `using System.Xml.Serialization;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

## Мінімальний приклад · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

## Дивіться також

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

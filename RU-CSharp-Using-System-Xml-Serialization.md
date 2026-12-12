[Українська](CSharp-Using-System-Xml-Serialization) · [Русский](RU-CSharp-Using-System-Xml-Serialization) · [English](EN-CSharp-Using-System-Xml-Serialization) · [Deutsch](DE-CSharp-Using-System-Xml-Serialization) · [Français](FR-CSharp-Using-System-Xml-Serialization) · [Italiano](IT-CSharp-Using-System-Xml-Serialization) · [Español](ES-CSharp-Using-System-Xml-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Serialization) · [日本語](JA-CSharp-Using-System-Xml-Serialization) · [한국어](KO-CSharp-Using-System-Xml-Serialization)

# `using System.Xml.Serialization;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Преобразование открытых свойств объектов в элементы и атрибуты XML.

Основной тип `XmlSerializer`.

## Когда использовать

Используйте `XmlSerializer`, когда согласованный с клиентом XML нужно формировать из публичных членов объекта или простого типа.

## Подключение в движке

- Явная директива `using System.Xml.Serialization;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

## Короткий пример · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

## См. также

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)

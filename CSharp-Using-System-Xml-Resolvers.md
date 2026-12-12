[Українська](CSharp-Using-System-Xml-Resolvers) · [Русский](RU-CSharp-Using-System-Xml-Resolvers) · [English](EN-CSharp-Using-System-Xml-Resolvers) · [Deutsch](DE-CSharp-Using-System-Xml-Resolvers) · [Français](FR-CSharp-Using-System-Xml-Resolvers) · [Italiano](IT-CSharp-Using-System-Xml-Resolvers) · [Español](ES-CSharp-Using-System-Xml-Resolvers) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Resolvers) · [日本語](JA-CSharp-Using-System-Xml-Resolvers) · [한국어](KO-CSharp-Using-System-Xml-Resolvers)

# `using System.Xml.Resolvers;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Розв’язання XML-сутностей із попередньо завантажених даних.

Основний тип `XmlPreloadedResolver`.

## Коли використовувати

Налаштуйте `XmlPreloadedResolver`, коли обробник відомих XML-ресурсів має отримувати заздалегідь завантажені копії, зокрема в автономному режимі.

## Підключення в рушії

- Явна директива `using System.Xml.Resolvers;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Мінімальний приклад · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

## Дивіться також

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

[Українська](CSharp-Using-System-Security-Cryptography-Xml) · [Русский](RU-CSharp-Using-System-Security-Cryptography-Xml) · [English](EN-CSharp-Using-System-Security-Cryptography-Xml) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-Xml) · [Français](FR-CSharp-Using-System-Security-Cryptography-Xml) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-Xml) · [Español](ES-CSharp-Using-System-Security-Cryptography-Xml) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-Xml) · [日本語](JA-CSharp-Using-System-Security-Cryptography-Xml) · [한국어](KO-CSharp-Using-System-Security-Cryptography-Xml)

# `using System.Security.Cryptography.Xml;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Формати підпису й шифрування XML-документів.

Основний тип `SignedXml`.

## Коли використовувати

Створюйте `Reference` з ідентифікатором елемента, коли наявний XML-підпис має покривати визначену частину документа.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Security.Cryptography.Xml;`
- Збірки `System.Security.Cryptography.Xml.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

## Дивіться також

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

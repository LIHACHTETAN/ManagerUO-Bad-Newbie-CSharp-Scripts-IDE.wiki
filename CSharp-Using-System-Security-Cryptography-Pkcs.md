[Українська](CSharp-Using-System-Security-Cryptography-Pkcs) · [Русский](RU-CSharp-Using-System-Security-Cryptography-Pkcs) · [English](EN-CSharp-Using-System-Security-Cryptography-Pkcs) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-Pkcs) · [Français](FR-CSharp-Using-System-Security-Cryptography-Pkcs) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-Pkcs) · [Español](ES-CSharp-Using-System-Security-Cryptography-Pkcs) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-Pkcs) · [日本語](JA-CSharp-Using-System-Security-Cryptography-Pkcs) · [한국어](KO-CSharp-Using-System-Security-Cryptography-Pkcs)

# `using System.Security.Cryptography.Pkcs;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Підписані й зашифровані контейнери CMS/PKCS #7.

Основний тип `SignedCms`.

## Коли використовувати

Використовуйте `SignedCms`, коли інтеграція обмінюється контейнерами CMS або PKCS#7 і потрібно перевірити підпис над отриманим вмістом.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Security.Cryptography.Pkcs;`
- Збірки `System.Security.Cryptography.Pkcs.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Cryptography.Pkcs.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

## Дивіться також

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

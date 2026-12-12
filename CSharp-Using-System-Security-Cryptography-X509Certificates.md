[Українська](CSharp-Using-System-Security-Cryptography-X509Certificates) · [Русский](RU-CSharp-Using-System-Security-Cryptography-X509Certificates) · [English](EN-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Français](FR-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Español](ES-CSharp-Using-System-Security-Cryptography-X509Certificates) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-X509Certificates) · [日本語](JA-CSharp-Using-System-Security-Cryptography-X509Certificates) · [한국어](KO-CSharp-Using-System-Security-Cryptography-X509Certificates)

# `using System.Security.Cryptography.X509Certificates;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Сертифікати X.509, запити й ланцюжки довіри.

Основний тип `X509Certificate2`.

## Коли використовувати

Використовуйте `X500DistinguishedName`, коли треба представити або переглянути ім’я суб’єкта X.509 перед перевіркою самого сертифіката.

## Підключення в рушії

- Явна директива `using System.Security.Cryptography.X509Certificates;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Security.Cryptography.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

## Мінімальний приклад · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

## Дивіться також

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)

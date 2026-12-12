[Українська](CSharp-Using-System-Security-Cryptography-X509Certificates) · [Русский](RU-CSharp-Using-System-Security-Cryptography-X509Certificates) · [English](EN-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Français](FR-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Español](ES-CSharp-Using-System-Security-Cryptography-X509Certificates) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-X509Certificates) · [日本語](JA-CSharp-Using-System-Security-Cryptography-X509Certificates) · [한국어](KO-CSharp-Using-System-Security-Cryptography-X509Certificates)

# `using System.Security.Cryptography.X509Certificates;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Сертификаты X.509, запросы и цепочки доверия.

Основной тип `X509Certificate2`.

## Когда использовать

Используйте `X500DistinguishedName`, когда нужно представить или просмотреть имя субъекта X.509 перед проверкой сертификата.

## Подключение в движке

- Явная директива `using System.Security.Cryptography.X509Certificates;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Security.Cryptography.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

## Короткий пример · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

## См. также

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)

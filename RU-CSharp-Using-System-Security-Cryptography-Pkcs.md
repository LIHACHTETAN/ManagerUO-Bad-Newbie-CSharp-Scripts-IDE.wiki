[Українська](CSharp-Using-System-Security-Cryptography-Pkcs) · [Русский](RU-CSharp-Using-System-Security-Cryptography-Pkcs) · [English](EN-CSharp-Using-System-Security-Cryptography-Pkcs) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-Pkcs) · [Français](FR-CSharp-Using-System-Security-Cryptography-Pkcs) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-Pkcs) · [Español](ES-CSharp-Using-System-Security-Cryptography-Pkcs) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-Pkcs) · [日本語](JA-CSharp-Using-System-Security-Cryptography-Pkcs) · [한국어](KO-CSharp-Using-System-Security-Cryptography-Pkcs)

# `using System.Security.Cryptography.Pkcs;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Подписанные и зашифрованные контейнеры CMS/PKCS #7.

Основной тип `SignedCms`.

## Когда использовать

Используйте `SignedCms`, когда интеграция обменивается контейнерами CMS или PKCS#7 и требуется проверить подпись полученного содержимого.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Security.Cryptography.Pkcs;`
- Сборки `System.Security.Cryptography.Pkcs.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Cryptography.Pkcs.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

## См. также

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)

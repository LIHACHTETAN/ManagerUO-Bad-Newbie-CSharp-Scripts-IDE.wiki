[Українська](CSharp-Using-System-Security-Cryptography-X509Certificates) · [Русский](RU-CSharp-Using-System-Security-Cryptography-X509Certificates) · [English](EN-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Français](FR-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Español](ES-CSharp-Using-System-Security-Cryptography-X509Certificates) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-X509Certificates) · [日本語](JA-CSharp-Using-System-Security-Cryptography-X509Certificates) · [한국어](KO-CSharp-Using-System-Security-Cryptography-X509Certificates)

# `using System.Security.Cryptography.X509Certificates;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Liest und verwaltet X.509-Zertifikate, Anträge und Zertifikatsketten.

Beispieltyp `X509Certificate2`.

## Wann verwenden

Stellen Sie mit `X500DistinguishedName` den X.509-Antragstellernamen dar oder prüfen Sie ihn vor der Zertifikatsprüfung.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Cryptography.X509Certificates;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Security.Cryptography.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)

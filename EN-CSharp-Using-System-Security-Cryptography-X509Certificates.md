[Українська](CSharp-Using-System-Security-Cryptography-X509Certificates) · [Русский](RU-CSharp-Using-System-Security-Cryptography-X509Certificates) · [English](EN-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Français](FR-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Español](ES-CSharp-Using-System-Security-Cryptography-X509Certificates) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-X509Certificates) · [日本語](JA-CSharp-Using-System-Security-Cryptography-X509Certificates) · [한국어](KO-CSharp-Using-System-Security-Cryptography-X509Certificates)

# `using System.Security.Cryptography.X509Certificates;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Reads and manages X.509 certificates, requests and certificate chains.

Representative type `X509Certificate2`.

## When to use it

Use `X500DistinguishedName` to represent or inspect an X.509 subject name before validating the certificate itself.

## Availability in the engine

- Explicit directive `using System.Security.Cryptography.X509Certificates;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Security.Cryptography.dll`
- Assembly forwards types to another DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

## Quick example · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

## Related topics

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)

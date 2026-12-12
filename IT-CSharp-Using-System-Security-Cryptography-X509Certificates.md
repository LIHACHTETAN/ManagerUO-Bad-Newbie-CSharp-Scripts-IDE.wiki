[Українська](CSharp-Using-System-Security-Cryptography-X509Certificates) · [Русский](RU-CSharp-Using-System-Security-Cryptography-X509Certificates) · [English](EN-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Français](FR-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Español](ES-CSharp-Using-System-Security-Cryptography-X509Certificates) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-X509Certificates) · [日本語](JA-CSharp-Using-System-Security-Cryptography-X509Certificates) · [한국어](KO-CSharp-Using-System-Security-Cryptography-X509Certificates)

# `using System.Security.Cryptography.X509Certificates;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Legge e gestisce certificati X.509, richieste e catene di certificati.

Tipo rappresentativo `X509Certificate2`.

## Quando usarlo

Usa `X500DistinguishedName` per rappresentare o ispezionare il soggetto X.509 prima della convalida del certificato.

## Disponibilità nel motore

- Direttiva esplicita `using System.Security.Cryptography.X509Certificates;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Security.Cryptography.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

## Esempio breve · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

## Argomenti correlati

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)

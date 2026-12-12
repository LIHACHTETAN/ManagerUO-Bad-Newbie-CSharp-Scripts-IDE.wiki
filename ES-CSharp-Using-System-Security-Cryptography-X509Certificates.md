[Українська](CSharp-Using-System-Security-Cryptography-X509Certificates) · [Русский](RU-CSharp-Using-System-Security-Cryptography-X509Certificates) · [English](EN-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Français](FR-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Español](ES-CSharp-Using-System-Security-Cryptography-X509Certificates) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-X509Certificates) · [日本語](JA-CSharp-Using-System-Security-Cryptography-X509Certificates) · [한국어](KO-CSharp-Using-System-Security-Cryptography-X509Certificates)

# `using System.Security.Cryptography.X509Certificates;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Lee y administra certificados X.509, solicitudes y cadenas de certificados.

Tipo representativo `X509Certificate2`.

## Cuándo usarlo

Usa `X500DistinguishedName` para representar o inspeccionar el sujeto X.509 antes de validar el certificado.

## Disponibilidad en el motor

- Directiva explícita `using System.Security.Cryptography.X509Certificates;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Security.Cryptography.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

## Ejemplo breve · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

## Temas relacionados

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

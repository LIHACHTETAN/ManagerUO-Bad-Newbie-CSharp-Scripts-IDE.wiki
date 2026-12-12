[Українська](CSharp-Using-System-Net-Security) · [Русский](RU-CSharp-Using-System-Net-Security) · [English](EN-CSharp-Using-System-Net-Security) · [Deutsch](DE-CSharp-Using-System-Net-Security) · [Français](FR-CSharp-Using-System-Net-Security) · [Italiano](IT-CSharp-Using-System-Net-Security) · [Español](ES-CSharp-Using-System-Net-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Security) · [日本語](JA-CSharp-Using-System-Net-Security) · [한국어](KO-CSharp-Using-System-Net-Security)

# `using System.Net.Security;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Configura TLS y la autenticación de flujos protegidos.

Tipo representativo `SslClientAuthenticationOptions`.

## Cuándo usarlo

Si la aplicación gestiona el TLS del cliente mediante `SslStream`, indica el nombre DNS esperado del servidor en `SslClientAuthenticationOptions.TargetHost`.

## Disponibilidad en el motor

- Directiva explícita `using System.Net.Security;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Primitives.dll`, `System.Net.Security.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Ejemplo breve · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

## Temas relacionados

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

[Українська](CSharp-Using-System-Net) · [Русский](RU-CSharp-Using-System-Net) · [English](EN-CSharp-Using-System-Net) · [Deutsch](DE-CSharp-Using-System-Net) · [Français](FR-CSharp-Using-System-Net) · [Italiano](IT-CSharp-Using-System-Net) · [Español](ES-CSharp-Using-System-Net) · [繁體中文](ZH-TW-CSharp-Using-System-Net) · [日本語](JA-CSharp-Using-System-Net) · [한국어](KO-CSharp-Using-System-Net)

# `using System.Net;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Representa direcciones IP, puntos de conexión, cookies y configuración de conexión.

Tipo representativo `IPAddress`.

## Cuándo usarlo

Para un servicio de prueba que acepte solo conexiones locales, elige `IPAddress.Loopback` y un puerto en un `IPEndPoint`.

## Disponibilidad en el motor

- Directiva explícita `using System.Net;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Ejemplo breve · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

## Temas relacionados

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

[Українська](CSharp-Using-System-Net-NetworkInformation) · [Русский](RU-CSharp-Using-System-Net-NetworkInformation) · [English](EN-CSharp-Using-System-Net-NetworkInformation) · [Deutsch](DE-CSharp-Using-System-Net-NetworkInformation) · [Français](FR-CSharp-Using-System-Net-NetworkInformation) · [Italiano](IT-CSharp-Using-System-Net-NetworkInformation) · [Español](ES-CSharp-Using-System-Net-NetworkInformation) · [繁體中文](ZH-TW-CSharp-Using-System-Net-NetworkInformation) · [日本語](JA-CSharp-Using-System-Net-NetworkInformation) · [한국어](KO-CSharp-Using-System-Net-NetworkInformation)

# `using System.Net.NetworkInformation;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Modela direcciones de interfaces de red y obtiene estadísticas locales.

Tipo representativo `PhysicalAddress`.

## Cuándo usarlo

Usa `PhysicalAddress.Parse` en una herramienta de diagnóstico para validar una dirección MAC conocida y comprobar su longitud en bytes.

## Disponibilidad en el motor

- Directiva explícita `using System.Net.NetworkInformation;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

## Ejemplo breve · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

## Temas relacionados

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

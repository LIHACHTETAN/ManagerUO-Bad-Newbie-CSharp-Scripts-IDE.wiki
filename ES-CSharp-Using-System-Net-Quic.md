[Українська](CSharp-Using-System-Net-Quic) · [Русский](RU-CSharp-Using-System-Net-Quic) · [English](EN-CSharp-Using-System-Net-Quic) · [Deutsch](DE-CSharp-Using-System-Net-Quic) · [Français](FR-CSharp-Using-System-Net-Quic) · [Italiano](IT-CSharp-Using-System-Net-Quic) · [Español](ES-CSharp-Using-System-Net-Quic) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Quic) · [日本語](JA-CSharp-Using-System-Net-Quic) · [한국어](KO-CSharp-Using-System-Net-Quic)

# `using System.Net.Quic;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Representa conexiones QUIC y sus flujos multiplexados.

Tipo representativo `QuicConnection`.

## Cuándo usarlo

Comprueba `QuicConnection.IsSupported` antes de elegir QUIC y ofrece otro transporte si la plataforma no lo admite.

## Disponibilidad en el motor

- Directiva explícita `using System.Net.Quic;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Quic.dll`

## Ejemplo breve · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

## Temas relacionados

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

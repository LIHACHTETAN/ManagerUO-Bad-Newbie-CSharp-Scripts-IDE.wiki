[Українська](CSharp-Using-System-Net-Mime) · [Русский](RU-CSharp-Using-System-Net-Mime) · [English](EN-CSharp-Using-System-Net-Mime) · [Deutsch](DE-CSharp-Using-System-Net-Mime) · [Français](FR-CSharp-Using-System-Net-Mime) · [Italiano](IT-CSharp-Using-System-Net-Mime) · [Español](ES-CSharp-Using-System-Net-Mime) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mime) · [日本語](JA-CSharp-Using-System-Net-Mime) · [한국어](KO-CSharp-Using-System-Net-Mime)

# `using System.Net.Mime;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Describe los tipos de contenido MIME, la disposición de adjuntos y las codificaciones de transferencia.

Tipo representativo `ContentType`.

## Cuándo usarlo

Analiza la declaración MIME de un adjunto de texto con `ContentType` y conserva por separado el valor `charset`.

## Disponibilidad en el motor

- Directiva explícita `using System.Net.Mime;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Mail.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Mail.dll`

## Ejemplo breve · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

## Temas relacionados

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

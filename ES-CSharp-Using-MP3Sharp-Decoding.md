[Українська](CSharp-Using-MP3Sharp-Decoding) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding) · [English](EN-CSharp-Using-MP3Sharp-Decoding) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding) · [Français](FR-CSharp-Using-MP3Sharp-Decoding) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding) · [Español](ES-CSharp-Using-MP3Sharp-Decoding) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding)

# `using MP3Sharp.Decoding;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene el lector de flujo de bits MP3, el decodificador y los metadatos de las tramas.

Tipo representativo `Decoder`.

## Cuándo usarlo

Prueba `Decoder` con una trama MP3 conocida para aislar un problema de lectura o decodificación.

## Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Decoding;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

## Ejemplo breve · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

## Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

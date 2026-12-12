[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders)

# `using MP3Sharp.Decoding.Decoders;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Define la interfaz del decodificador y las implementaciones específicas de cada capa MPEG.

Tipo representativo `IFrameDecoder`.

## Cuándo usarlo

Revisa qué implementación de `IFrameDecoder` decodifica la capa MPEG que estás investigando.

## Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Decoding.Decoders;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

## Ejemplo breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

## Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

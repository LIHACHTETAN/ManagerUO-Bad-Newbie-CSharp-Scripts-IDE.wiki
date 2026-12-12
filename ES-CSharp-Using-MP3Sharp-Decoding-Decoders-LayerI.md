[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI)

# `using MP3Sharp.Decoding.Decoders.LayerI;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene la implementación de la decodificación por subbandas de MPEG Layer I.

Tipo representativo `SubbandLayer1`.

## Cuándo usarlo

Prueba `SubbandLayer1` con una muestra MPEG Layer I cuando el fallo afecte al procesamiento de subbandas.

## Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Decoding.Decoders.LayerI;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

## Ejemplo breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

## Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

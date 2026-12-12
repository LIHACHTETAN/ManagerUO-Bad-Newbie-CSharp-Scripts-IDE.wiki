[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII)

# `using MP3Sharp.Decoding.Decoders.LayerII;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene la implementación de la decodificación por subbandas de MPEG Layer II.

Tipo representativo `SubbandLayer2`.

## Cuándo usarlo

Usa una muestra MPEG Layer II para examinar `SubbandLayer2` al depurar la asignación de bits y la decodificación de subbandas.

## Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Decoding.Decoders.LayerII;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

## Ejemplo breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;

System.Console.WriteLine(typeof(SubbandLayer2).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;
using System;

Console.WriteLine(typeof(SubbandLayer2).GetConstructors().Length);
```

## Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

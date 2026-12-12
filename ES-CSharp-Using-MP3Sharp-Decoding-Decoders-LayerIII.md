[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII)

# `using MP3Sharp.Decoding.Decoders.LayerIII;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Define los metadatos de gránulos y factores de escala de MPEG Layer III.

Tipo representativo `GranuleInfo`.

## Cuándo usarlo

Usa `GranuleInfo` para comparar los metadatos de los gránulos de una trama y un canal al depurar MPEG Layer III.

## Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Decoding.Decoders.LayerIII;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

## Ejemplo breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

## Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

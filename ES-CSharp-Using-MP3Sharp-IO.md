[Українська](CSharp-Using-MP3Sharp-IO) · [Русский](RU-CSharp-Using-MP3Sharp-IO) · [English](EN-CSharp-Using-MP3Sharp-IO) · [Deutsch](DE-CSharp-Using-MP3Sharp-IO) · [Français](FR-CSharp-Using-MP3Sharp-IO) · [Italiano](IT-CSharp-Using-MP3Sharp-IO) · [Español](ES-CSharp-Using-MP3Sharp-IO) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-IO) · [日本語](JA-CSharp-Using-MP3Sharp-IO) · [한국어](KO-CSharp-Using-MP3Sharp-IO)

# `using MP3Sharp.IO;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Proporciona funciones auxiliares para datos RIFF/WAV y salida de audio con búfer.

Tipo representativo `WaveFile`.

## Cuándo usarlo

Usa `WaveFile` para guardar el PCM de una prueba del decodificador como RIFF/WAV y escucharlo o compararlo.

## Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.IO;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

## Ejemplo breve · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

## Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

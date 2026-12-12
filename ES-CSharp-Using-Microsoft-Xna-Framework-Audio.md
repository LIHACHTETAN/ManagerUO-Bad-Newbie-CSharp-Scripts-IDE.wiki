[Українська](CSharp-Using-Microsoft-Xna-Framework-Audio) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Audio) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Audio) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Audio) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Audio) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Audio)

# `using Microsoft.Xna.Framework.Audio;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Efectos de sonido, transmisión de audio y canales en FNA.

Tipo representativo `AudioChannels`.

## Cuándo usarlo

Registra la disposición de canales esperada en los metadatos de un audio.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Audio;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Audio;

System.Console.WriteLine(typeof(AudioChannels).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Audio;

AudioChannels layout = AudioChannels.Stereo;
Console.WriteLine((int)layout);
```

## Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

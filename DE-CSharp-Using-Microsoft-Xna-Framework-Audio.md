[Українська](CSharp-Using-Microsoft-Xna-Framework-Audio) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Audio) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Audio) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Audio) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Audio) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Audio)

# `using Microsoft.Xna.Framework.Audio;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Soundeffekte, gestreamtes Audio und Kanalkonfigurationen in FNA.

Beispieltyp `AudioChannels`.

## Wann verwenden

Speichere das erwartete Kanallayout in den Metadaten eines Audioclips.

## Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Audio;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

## Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Audio;

System.Console.WriteLine(typeof(AudioChannels).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Audio;

AudioChannels layout = AudioChannels.Stereo;
Console.WriteLine((int)layout);
```

## Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

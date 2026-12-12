[Українська](CSharp-Using-Microsoft-Xna-Framework-Input) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Input) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Input) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Input) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Input) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Input) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Input) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Input) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Input) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Input)

# `using Microsoft.Xna.Framework.Input;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Tastatur, Gamepad, Maus und zugehörige Zustände.

Beispieltyp `Keys`.

## Wann verwenden

Speichere die ausgewählte Kurztaste in einer Tastenbelegung vor der Abfrage der Hardware.

## Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Input;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

## Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Input;

System.Console.WriteLine(typeof(Keys).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Input;

Keys hotkey = Keys.F5;
Console.WriteLine(hotkey);
```

## Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

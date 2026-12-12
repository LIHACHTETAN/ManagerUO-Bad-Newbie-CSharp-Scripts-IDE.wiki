[Українська](CSharp-Using-System-Runtime-Intrinsics-X86) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-X86) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-X86) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-X86) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-X86) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-X86) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-X86) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-X86) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-X86) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-X86)

# `using System.Runtime.Intrinsics.X86;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt Vektor- und Prozessoranweisungen für x86 und x64 bereit.

Beispieltyp `Avx2`.

## Wann verwenden

Wählen Sie mit `Avx2.IsSupported` eine gemessene AVX2-Schleife und behalten Sie die portable Variante bei.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Intrinsics.X86;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)

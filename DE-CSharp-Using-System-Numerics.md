[Українська](CSharp-Using-System-Numerics) · [Русский](RU-CSharp-Using-System-Numerics) · [English](EN-CSharp-Using-System-Numerics) · [Deutsch](DE-CSharp-Using-System-Numerics) · [Français](FR-CSharp-Using-System-Numerics) · [Italiano](IT-CSharp-Using-System-Numerics) · [Español](ES-CSharp-Using-System-Numerics) · [繁體中文](ZH-TW-CSharp-Using-System-Numerics) · [日本語](JA-CSharp-Using-System-Numerics) · [한국어](KO-CSharp-Using-System-Numerics)

# `using System.Numerics;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt Ganzzahlen beliebiger Größe, komplexe Zahlen und numerische Vektoren bereit.

Beispieltyp `BigInteger`.

## Wann verwenden

Verwenden Sie `BigInteger` für Werte oberhalb von `long` und prüfen Sie vor der Rückkonvertierung den Zielbereich.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Numerics;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

## Verwandte Themen

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)

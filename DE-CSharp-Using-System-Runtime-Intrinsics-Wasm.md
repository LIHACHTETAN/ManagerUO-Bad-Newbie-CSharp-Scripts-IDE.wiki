[Українська](CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-Wasm)

# `using System.Runtime.Intrinsics.Wasm;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt gepackte SIMD-Anweisungen für WebAssembly-Ziele bereit.

Beispieltyp `PackedSimd`.

## Wann verwenden

Prüfen Sie `PackedSimd.IsSupported`, bevor Sie in einem WebAssembly-Build gepackte Vektoren einsetzen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Intrinsics.Wasm;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)

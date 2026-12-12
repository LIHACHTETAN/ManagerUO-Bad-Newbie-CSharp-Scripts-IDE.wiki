[Українська](CSharp-Using-System-Runtime-Intrinsics-Arm) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-Arm) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-Arm) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-Arm) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-Arm) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-Arm)

# `using System.Runtime.Intrinsics.Arm;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Espone istruzioni vettoriali e di elaborazione specifiche di ARM.

Tipo rappresentativo `AdvSimd`.

## Quando usarlo

Controlla `AdvSimd.IsSupported` prima del percorso ARM SIMD e mantieni una variante portabile per gli altri dispositivi.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Intrinsics.Arm;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)

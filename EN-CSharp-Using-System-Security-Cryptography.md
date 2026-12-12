[Українська](CSharp-Using-System-Security-Cryptography) · [Русский](RU-CSharp-Using-System-Security-Cryptography) · [English](EN-CSharp-Using-System-Security-Cryptography) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography) · [Français](FR-CSharp-Using-System-Security-Cryptography) · [Italiano](IT-CSharp-Using-System-Security-Cryptography) · [Español](ES-CSharp-Using-System-Security-Cryptography) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography) · [日本語](JA-CSharp-Using-System-Security-Cryptography) · [한국어](KO-CSharp-Using-System-Security-Cryptography)

# `using System.Security.Cryptography;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Provides hashing, secure random values and encryption primitives.

Representative type `SHA256`.

## When to use it

Use `SHA256.HashData` to calculate a byte payload's fingerprint and compare it with an expected value from a trusted source.

## Availability in the engine

- Explicit directive `using System.Security.Cryptography;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

## Quick example · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

## Related topics

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)

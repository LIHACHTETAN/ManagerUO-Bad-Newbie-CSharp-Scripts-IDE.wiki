[Українська](CSharp-Using-System-Security-Cryptography) · [Русский](RU-CSharp-Using-System-Security-Cryptography) · [English](EN-CSharp-Using-System-Security-Cryptography) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography) · [Français](FR-CSharp-Using-System-Security-Cryptography) · [Italiano](IT-CSharp-Using-System-Security-Cryptography) · [Español](ES-CSharp-Using-System-Security-Cryptography) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography) · [日本語](JA-CSharp-Using-System-Security-Cryptography) · [한국어](KO-CSharp-Using-System-Security-Cryptography)

# `using System.Security.Cryptography;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Fornisce funzioni di hashing, valori casuali sicuri e primitive di cifratura.

Tipo rappresentativo `SHA256`.

## Quando usarlo

Calcola l’impronta dei byte con `SHA256.HashData` e confrontala con un valore atteso da una fonte attendibile.

## Disponibilità nel motore

- Direttiva esplicita `using System.Security.Cryptography;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

## Esempio breve · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

## Argomenti correlati

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)

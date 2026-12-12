[Українська](CSharp-Using-System-Security-Permissions) · [Русский](RU-CSharp-Using-System-Security-Permissions) · [English](EN-CSharp-Using-System-Security-Permissions) · [Deutsch](DE-CSharp-Using-System-Security-Permissions) · [Français](FR-CSharp-Using-System-Security-Permissions) · [Italiano](IT-CSharp-Using-System-Security-Permissions) · [Español](ES-CSharp-Using-System-Security-Permissions) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Permissions) · [日本語](JA-CSharp-Using-System-Security-Permissions) · [한국어](KO-CSharp-Using-System-Security-Permissions)

# `using System.Security.Permissions;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene i vecchi attributi di sicurezza per l’accesso al codice usati dagli assembly storici.

Tipo rappresentativo `SecurityPermissionAttribute`.

## Quando usarlo

Cerca `SecurityPermissionAttribute` durante una migrazione da .NET Framework per trovare dipendenze dalla vecchia sicurezza per l’accesso al codice.

## Disponibilità nel motore

- Direttiva esplicita `using System.Security.Permissions;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Esempio breve · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

## Argomenti correlati

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)

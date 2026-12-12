[Українська](CSharp-Using-Microsoft-Win32) · [Русский](RU-CSharp-Using-Microsoft-Win32) · [English](EN-CSharp-Using-Microsoft-Win32) · [Deutsch](DE-CSharp-Using-Microsoft-Win32) · [Français](FR-CSharp-Using-Microsoft-Win32) · [Italiano](IT-CSharp-Using-Microsoft-Win32) · [Español](ES-CSharp-Using-Microsoft-Win32) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32) · [日本語](JA-CSharp-Using-Microsoft-Win32) · [한국어](KO-CSharp-Using-Microsoft-Win32)

# `using Microsoft.Win32;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Chiavi, radici e viste del Registro di Windows.

Tipo rappresentativo `RegistryHive`.

## Quando usarlo

Descrivi l’ambito di un’impostazione con RegistryHive in uno strumento Windows.

## Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Win32;`
- Client grafico, Sessione in background, Editor offline
- Assembly `Microsoft.Win32.Registry.dll`
- L’assembly inoltra i tipi a un’altra DLL `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

## Esempio breve · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

## Argomenti correlati

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`

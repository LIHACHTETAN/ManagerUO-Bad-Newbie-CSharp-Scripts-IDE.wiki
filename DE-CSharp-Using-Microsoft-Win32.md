[Українська](CSharp-Using-Microsoft-Win32) · [Русский](RU-CSharp-Using-Microsoft-Win32) · [English](EN-CSharp-Using-Microsoft-Win32) · [Deutsch](DE-CSharp-Using-Microsoft-Win32) · [Français](FR-CSharp-Using-Microsoft-Win32) · [Italiano](IT-CSharp-Using-Microsoft-Win32) · [Español](ES-CSharp-Using-Microsoft-Win32) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32) · [日本語](JA-CSharp-Using-Microsoft-Win32) · [한국어](KO-CSharp-Using-Microsoft-Win32)

# `using Microsoft.Win32;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Windows-Registrierung mit Schlüsseln, Stammknoten und Ansichten.

Beispieltyp `RegistryHive`.

## Wann verwenden

Beschreibe den Speicherbereich einer Einstellung mit RegistryHive in einem Windows-Werkzeug.

## Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Win32;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `Microsoft.Win32.Registry.dll`
- Assembly leitet Typen an eine andere DLL weiter `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

## Kurzes Beispiel · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

## Verwandte Themen

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`

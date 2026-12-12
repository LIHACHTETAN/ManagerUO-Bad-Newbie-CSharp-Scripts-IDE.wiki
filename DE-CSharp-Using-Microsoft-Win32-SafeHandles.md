[Українська](CSharp-Using-Microsoft-Win32-SafeHandles) · [Русский](RU-CSharp-Using-Microsoft-Win32-SafeHandles) · [English](EN-CSharp-Using-Microsoft-Win32-SafeHandles) · [Deutsch](DE-CSharp-Using-Microsoft-Win32-SafeHandles) · [Français](FR-CSharp-Using-Microsoft-Win32-SafeHandles) · [Italiano](IT-CSharp-Using-Microsoft-Win32-SafeHandles) · [Español](ES-CSharp-Using-Microsoft-Win32-SafeHandles) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32-SafeHandles) · [日本語](JA-CSharp-Using-Microsoft-Win32-SafeHandles) · [한국어](KO-CSharp-Using-Microsoft-Win32-SafeHandles)

# `using Microsoft.Win32.SafeHandles;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Verwaltete Wrapper für native Handles.

Beispieltyp `SafeFileHandle`.

## Wann verwenden

Lege beim Einbinden eines nativen Handles die Lebensdauer fest. Setze ownsHandle, wenn der Wrapper für die Freigabe zuständig ist.

## Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Win32.SafeHandles;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`
- Assembly leitet Typen an eine andere DLL weiter `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`

## Kurzes Beispiel · .cs

```csharp
using Microsoft.Win32.SafeHandles;

System.Console.WriteLine(typeof(SafeFileHandle).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Win32.SafeHandles;

using var sentinel = new SafeFileHandle(IntPtr.Zero, ownsHandle: false);
Console.WriteLine(sentinel.IsInvalid);
```

## Verwandte Themen

- [Microsoft Learn · Microsoft.Win32.SafeHandles](https://learn.microsoft.com/dotnet/api/microsoft.win32.safehandles?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles?view=net-10.0`

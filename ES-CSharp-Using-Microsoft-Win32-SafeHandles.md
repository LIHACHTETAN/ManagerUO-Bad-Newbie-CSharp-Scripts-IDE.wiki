[Українська](CSharp-Using-Microsoft-Win32-SafeHandles) · [Русский](RU-CSharp-Using-Microsoft-Win32-SafeHandles) · [English](EN-CSharp-Using-Microsoft-Win32-SafeHandles) · [Deutsch](DE-CSharp-Using-Microsoft-Win32-SafeHandles) · [Français](FR-CSharp-Using-Microsoft-Win32-SafeHandles) · [Italiano](IT-CSharp-Using-Microsoft-Win32-SafeHandles) · [Español](ES-CSharp-Using-Microsoft-Win32-SafeHandles) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32-SafeHandles) · [日本語](JA-CSharp-Using-Microsoft-Win32-SafeHandles) · [한국어](KO-CSharp-Using-Microsoft-Win32-SafeHandles)

# `using Microsoft.Win32.SafeHandles;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contenedores administrados para identificadores nativos.

Tipo representativo `SafeFileHandle`.

## Cuándo usarlo

Indica quién libera un identificador recibido por interoperabilidad. Usa ownsHandle si el contenedor gestiona su ciclo de vida.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.Win32.SafeHandles;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.Win32.SafeHandles;

System.Console.WriteLine(typeof(SafeFileHandle).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Win32.SafeHandles;

using var sentinel = new SafeFileHandle(IntPtr.Zero, ownsHandle: false);
Console.WriteLine(sentinel.IsInvalid);
```

## Temas relacionados

- [Microsoft Learn · Microsoft.Win32.SafeHandles](https://learn.microsoft.com/dotnet/api/microsoft.win32.safehandles?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles?view=net-10.0`

[Українська](CSharp-Using-Microsoft-Win32) · [Русский](RU-CSharp-Using-Microsoft-Win32) · [English](EN-CSharp-Using-Microsoft-Win32) · [Deutsch](DE-CSharp-Using-Microsoft-Win32) · [Français](FR-CSharp-Using-Microsoft-Win32) · [Italiano](IT-CSharp-Using-Microsoft-Win32) · [Español](ES-CSharp-Using-Microsoft-Win32) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32) · [日本語](JA-CSharp-Using-Microsoft-Win32) · [한국어](KO-CSharp-Using-Microsoft-Win32)

# `using Microsoft.Win32;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Claves, ramas y vistas del Registro de Windows.

Tipo representativo `RegistryHive`.

## Cuándo usarlo

Describe el ámbito de un ajuste con RegistryHive en una herramienta de Windows.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.Win32;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.Win32.Registry.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

## Temas relacionados

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`

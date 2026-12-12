[Українська](CSharp-Using-System-Diagnostics-Eventing-Reader) · [Русский](RU-CSharp-Using-System-Diagnostics-Eventing-Reader) · [English](EN-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Français](FR-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Italiano](IT-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Español](ES-CSharp-Using-System-Diagnostics-Eventing-Reader) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Eventing-Reader) · [日本語](JA-CSharp-Using-System-Diagnostics-Eventing-Reader) · [한국어](KO-CSharp-Using-System-Diagnostics-Eventing-Reader)

# `using System.Diagnostics.Eventing.Reader;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Lectores, consultas y metadatos del registro de eventos de Windows.

Tipo representativo `PathType`.

## Cuándo usarlo

Elige un registro por nombre o por archivo. El acceso requiere Windows y la biblioteca EventLog.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Diagnostics.Eventing.Reader;`
- Ensamblados `System.Diagnostics.EventLog.dll`
- El ensamblado reenvía tipos a otra DLL `System.Diagnostics.EventLog.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

## Temas relacionados

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`

[Українська](CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [English](EN-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-ObjectiveC)

# `using System.Runtime.InteropServices.ObjectiveC;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene tipos de interoperabilidad con seguimiento para Objective-C en plataformas Apple.

Tipo representativo `ObjectiveCTrackedTypeAttribute`.

## Cuándo usarlo

Consulta `ObjectiveCTrackedTypeAttribute` al revisar tipos rastreados por el entorno de interoperabilidad Objective-C de Apple.

## Disponibilidad en el motor

- Directiva explícita `using System.Runtime.InteropServices.ObjectiveC;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

## Ejemplo breve · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

## Temas relacionados

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

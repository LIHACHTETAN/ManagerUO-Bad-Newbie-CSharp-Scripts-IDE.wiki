[Українська](CSharp-Using-System-Runtime-Loader) · [Русский](RU-CSharp-Using-System-Runtime-Loader) · [English](EN-CSharp-Using-System-Runtime-Loader) · [Deutsch](DE-CSharp-Using-System-Runtime-Loader) · [Français](FR-CSharp-Using-System-Runtime-Loader) · [Italiano](IT-CSharp-Using-System-Runtime-Loader) · [Español](ES-CSharp-Using-System-Runtime-Loader) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Loader) · [日本語](JA-CSharp-Using-System-Runtime-Loader) · [한국어](KO-CSharp-Using-System-Runtime-Loader)

# `using System.Runtime.Loader;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Separa los contextos de carga de ensamblados y sus reglas de resolución.

Tipo representativo `AssemblyLoadContext`.

## Cuándo usarlo

Usa `AssemblyLoadContext.GetLoadContext` para determinar qué contexto cargó un ensamblado en una aplicación con complementos.

## Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Loader;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

## Ejemplo breve · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

## Temas relacionados

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

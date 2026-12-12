[Українська](CSharp-Using-System-Runtime-Serialization-Formatters) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters)

# `using System.Runtime.Serialization.Formatters;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene enumeraciones de compatibilidad de las API de formateadores heredadas.

Tipo representativo `TypeFilterLevel`.

## Cuándo usarlo

Al migrar datos heredados, interpreta `TypeFilterLevel` como configuración del formateador anterior.

## Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Serialization.Formatters;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Runtime.Serialization.Formatters.dll`
- El ensamblado reenvía tipos a otra DLL `System.Runtime.Serialization.Formatters.dll`

## Ejemplo breve · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Temas relacionados

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

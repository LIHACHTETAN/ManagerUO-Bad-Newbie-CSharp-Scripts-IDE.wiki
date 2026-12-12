[Українська](CSharp-Using-System-Reflection-PortableExecutable) · [Русский](RU-CSharp-Using-System-Reflection-PortableExecutable) · [English](EN-CSharp-Using-System-Reflection-PortableExecutable) · [Deutsch](DE-CSharp-Using-System-Reflection-PortableExecutable) · [Français](FR-CSharp-Using-System-Reflection-PortableExecutable) · [Italiano](IT-CSharp-Using-System-Reflection-PortableExecutable) · [Español](ES-CSharp-Using-System-Reflection-PortableExecutable) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-PortableExecutable) · [日本語](JA-CSharp-Using-System-Reflection-PortableExecutable) · [한국어](KO-CSharp-Using-System-Reflection-PortableExecutable)

# `using System.Reflection.PortableExecutable;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Inspecciona encabezados PE y CLR de archivos ejecutables y DLL.

Tipo representativo `PEReader`.

## Cuándo usarlo

Comprueba con `PEReader.HasMetadata` si una DLL en disco contiene metadatos .NET antes de inspeccionar las tablas.

## Disponibilidad en el motor

- Directiva explícita `using System.Reflection.PortableExecutable;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Reflection.Metadata.dll`

## Ejemplo breve · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

## Temas relacionados

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

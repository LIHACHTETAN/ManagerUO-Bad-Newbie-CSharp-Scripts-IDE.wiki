[Українська](CSharp-Using-System-IO-Packaging) · [Русский](RU-CSharp-Using-System-IO-Packaging) · [English](EN-CSharp-Using-System-IO-Packaging) · [Deutsch](DE-CSharp-Using-System-IO-Packaging) · [Français](FR-CSharp-Using-System-IO-Packaging) · [Italiano](IT-CSharp-Using-System-IO-Packaging) · [Español](ES-CSharp-Using-System-IO-Packaging) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Packaging) · [日本語](JA-CSharp-Using-System-IO-Packaging) · [한국어](KO-CSharp-Using-System-IO-Packaging)

# `using System.IO.Packaging;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Lee o escribe paquetes compuestos de partes y relaciones, como los contenedores Open XML.

Tipo representativo `Package`.

## Cuándo usarlo

Usa `Package` para buscar o crear relaciones entre las partes de un documento Open XML.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.IO.Packaging;`
- Ensamblados `System.IO.Packaging.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.Packaging.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

## Temas relacionados

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

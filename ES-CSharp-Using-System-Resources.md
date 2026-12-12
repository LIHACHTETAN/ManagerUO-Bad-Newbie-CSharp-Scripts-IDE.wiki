[Українська](CSharp-Using-System-Resources) · [Русский](RU-CSharp-Using-System-Resources) · [English](EN-CSharp-Using-System-Resources) · [Deutsch](DE-CSharp-Using-System-Resources) · [Français](FR-CSharp-Using-System-Resources) · [Italiano](IT-CSharp-Using-System-Resources) · [Español](ES-CSharp-Using-System-Resources) · [繁體中文](ZH-TW-CSharp-Using-System-Resources) · [日本語](JA-CSharp-Using-System-Resources) · [한국어](KO-CSharp-Using-System-Resources)

# `using System.Resources;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Lee, escribe y selecciona recursos compilados localizados.

Tipo representativo `ResourceWriter`.

## Cuándo usarlo

Usa `ResourceWriter` para convertir pares clave-valor, como textos de interfaz, en datos binarios `.resources`.

## Disponibilidad en el motor

- Directiva explícita `using System.Resources;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

## Temas relacionados

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

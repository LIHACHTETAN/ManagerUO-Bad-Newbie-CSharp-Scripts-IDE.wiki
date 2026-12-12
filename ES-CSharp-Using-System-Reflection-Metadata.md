[Українська](CSharp-Using-System-Reflection-Metadata) · [Русский](RU-CSharp-Using-System-Reflection-Metadata) · [English](EN-CSharp-Using-System-Reflection-Metadata) · [Deutsch](DE-CSharp-Using-System-Reflection-Metadata) · [Français](FR-CSharp-Using-System-Reflection-Metadata) · [Italiano](IT-CSharp-Using-System-Reflection-Metadata) · [Español](ES-CSharp-Using-System-Reflection-Metadata) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Metadata) · [日本語](JA-CSharp-Using-System-Reflection-Metadata) · [한국어](KO-CSharp-Using-System-Reflection-Metadata)

# `using System.Reflection.Metadata;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Lee o construye metadatos administrados sin ejecutar el ensamblado de destino.

Tipo representativo `BlobBuilder`.

## Cuándo usarlo

Usa `BlobBuilder` en herramientas de ensamblados para construir la secuencia exacta de bytes de un blob de metadatos.

## Disponibilidad en el motor

- Directiva explícita `using System.Reflection.Metadata;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

## Ejemplo breve · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

## Temas relacionados

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

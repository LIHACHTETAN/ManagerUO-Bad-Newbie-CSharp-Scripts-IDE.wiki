[Українська](CSharp-Using-System-IO-Compression) · [Русский](RU-CSharp-Using-System-IO-Compression) · [English](EN-CSharp-Using-System-IO-Compression) · [Deutsch](DE-CSharp-Using-System-IO-Compression) · [Français](FR-CSharp-Using-System-IO-Compression) · [Italiano](IT-CSharp-Using-System-IO-Compression) · [Español](ES-CSharp-Using-System-IO-Compression) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Compression) · [日本語](JA-CSharp-Using-System-IO-Compression) · [한국어](KO-CSharp-Using-System-IO-Compression)

# `using System.IO.Compression;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Comprime flujos y crea o lee archivos ZIP.

Tipo representativo `ZipArchive`.

## Cuándo usarlo

Para reunir varios archivos en un ZIP, asigna un nombre a cada entrada con `ZipArchive.CreateEntry` y libera el archivo ZIP para finalizarlo.

## Disponibilidad en el motor

- Directiva explícita `using System.IO.Compression;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

## Ejemplo breve · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

## Temas relacionados

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

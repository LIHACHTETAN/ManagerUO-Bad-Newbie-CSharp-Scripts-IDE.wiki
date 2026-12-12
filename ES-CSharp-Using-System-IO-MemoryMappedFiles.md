[Українська](CSharp-Using-System-IO-MemoryMappedFiles) · [Русский](RU-CSharp-Using-System-IO-MemoryMappedFiles) · [English](EN-CSharp-Using-System-IO-MemoryMappedFiles) · [Deutsch](DE-CSharp-Using-System-IO-MemoryMappedFiles) · [Français](FR-CSharp-Using-System-IO-MemoryMappedFiles) · [Italiano](IT-CSharp-Using-System-IO-MemoryMappedFiles) · [Español](ES-CSharp-Using-System-IO-MemoryMappedFiles) · [繁體中文](ZH-TW-CSharp-Using-System-IO-MemoryMappedFiles) · [日本語](JA-CSharp-Using-System-IO-MemoryMappedFiles) · [한국어](KO-CSharp-Using-System-IO-MemoryMappedFiles)

# `using System.IO.MemoryMappedFiles;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Asigna una región a memoria para acceder a datos binarios mediante desplazamientos.

Tipo representativo `MemoryMappedFile`.

## Cuándo usarlo

Usa una vista asignada para acceder repetidamente a campos binarios con desplazamientos conocidos y comprueba que el intervalo solicitado quepa en la vista.

## Disponibilidad en el motor

- Directiva explícita `using System.IO.MemoryMappedFiles;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.IO.MemoryMappedFiles.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.MemoryMappedFiles.dll`

## Ejemplo breve · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

## Temas relacionados

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

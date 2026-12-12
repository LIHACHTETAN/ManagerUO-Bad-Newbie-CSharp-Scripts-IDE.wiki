[Українська](CSharp-Using-System-IO) · [Русский](RU-CSharp-Using-System-IO) · [English](EN-CSharp-Using-System-IO) · [Deutsch](DE-CSharp-Using-System-IO) · [Français](FR-CSharp-Using-System-IO) · [Italiano](IT-CSharp-Using-System-IO) · [Español](ES-CSharp-Using-System-IO) · [繁體中文](ZH-TW-CSharp-Using-System-IO) · [日本語](JA-CSharp-Using-System-IO) · [한국어](KO-CSharp-Using-System-IO)

# `using System.IO;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Lee y escribe datos en flujos y archivos y administra directorios.

Tipo representativo `MemoryStream`.

## Cuándo usarlo

Usa `MemoryStream` para probar la lectura y escritura de bytes con la misma interfaz `Stream` que usas con archivos en producción.

## Disponibilidad en el motor

- Directiva explícita `using System.IO;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.IO.FileSystem.AccessControl.dll`, `System.IO.FileSystem.DriveInfo.dll`, `System.IO.FileSystem.Watcher.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.FileSystem.DriveInfo.dll`, `System.IO.FileSystem.Watcher.dll`, `System.IO.Packaging.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.IO;

System.Console.WriteLine(typeof(MemoryStream).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO;
using System;

using var stream = new MemoryStream();
stream.WriteByte(65);
stream.Position = 0;
Console.WriteLine(stream.ReadByte());
```

## Temas relacionados

- [Microsoft Learn · System.IO](https://learn.microsoft.com/dotnet/api/system.io?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

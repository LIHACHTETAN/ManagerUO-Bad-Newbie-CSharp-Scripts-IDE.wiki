[Українська](CSharp-Using-System-Buffers) · [Русский](RU-CSharp-Using-System-Buffers) · [English](EN-CSharp-Using-System-Buffers) · [Deutsch](DE-CSharp-Using-System-Buffers) · [Français](FR-CSharp-Using-System-Buffers) · [Italiano](IT-CSharp-Using-System-Buffers) · [Español](ES-CSharp-Using-System-Buffers) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers) · [日本語](JA-CSharp-Using-System-Buffers) · [한국어](KO-CSharp-Using-System-Buffers)

# `using System.Buffers;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Grupos de búferes y abstracciones de memoria.

Tipo representativo `ArrayPool<T>`.

## Cuándo usarlo

Alquila un arreglo temporal y devuélvelo en el bloque finally.

## Disponibilidad en el motor

- Directiva explícita `using System.Buffers;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Memory.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.Buffers;

System.Console.WriteLine(typeof(ArrayPool<int>).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(16);
try { buffer[0] = 42; Console.WriteLine(buffer[0]); }
finally { ArrayPool<byte>.Shared.Return(buffer); }
```

## Temas relacionados

- [Microsoft Learn · System.Buffers](https://learn.microsoft.com/dotnet/api/system.buffers?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers?view=net-10.0`

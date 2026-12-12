[Українська](CSharp-Using-System-Buffers-Text) · [Русский](RU-CSharp-Using-System-Buffers-Text) · [English](EN-CSharp-Using-System-Buffers-Text) · [Deutsch](DE-CSharp-Using-System-Buffers-Text) · [Français](FR-CSharp-Using-System-Buffers-Text) · [Italiano](IT-CSharp-Using-System-Buffers-Text) · [Español](ES-CSharp-Using-System-Buffers-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers-Text) · [日本語](JA-CSharp-Using-System-Buffers-Text) · [한국어](KO-CSharp-Using-System-Buffers-Text)

# `using System.Buffers.Text;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Análisis y formato en búferes UTF-8.

Tipo representativo `Utf8Parser`.

## Cuándo usarlo

Extrae el número inicial y continúa desde la cantidad de bytes consumidos.

## Disponibilidad en el motor

- Directiva explícita `using System.Buffers.Text;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.Buffers.Text;

System.Console.WriteLine(typeof(Utf8Parser).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Buffers.Text;

if (Utf8Parser.TryParse("42,iron"u8, out int amount, out int consumed))
    Console.WriteLine($"{amount} ({consumed} bytes)");
```

## Temas relacionados

- [Microsoft Learn · System.Buffers.Text](https://learn.microsoft.com/dotnet/api/system.buffers.text?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text?view=net-10.0`

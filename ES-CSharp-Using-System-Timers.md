[Українська](CSharp-Using-System-Timers) · [Русский](RU-CSharp-Using-System-Timers) · [English](EN-CSharp-Using-System-Timers) · [Deutsch](DE-CSharp-Using-System-Timers) · [Français](FR-CSharp-Using-System-Timers) · [Italiano](IT-CSharp-Using-System-Timers) · [Español](ES-CSharp-Using-System-Timers) · [繁體中文](ZH-TW-CSharp-Using-System-Timers) · [日本語](JA-CSharp-Using-System-Timers) · [한국어](KO-CSharp-Using-System-Timers)

# `using System.Timers;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Programa eventos únicos o repetidos al vencer el intervalo de un temporizador.

Tipo representativo `Timer`.

## Cuándo usarlo

Configura `AutoReset = false` en `System.Timers.Timer` si el diagnóstico requiere una sola llamada tras un intervalo.

## Disponibilidad en el motor

- Directiva explícita `using System.Timers;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.TypeConverter.dll`
- El ensamblado reenvía tipos a otra DLL `System.ComponentModel.TypeConverter.dll`

## Ejemplo breve · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

## Temas relacionados

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

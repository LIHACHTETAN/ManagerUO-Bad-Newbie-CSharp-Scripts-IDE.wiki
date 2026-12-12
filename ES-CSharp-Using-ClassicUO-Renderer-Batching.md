[Українська](CSharp-Using-ClassicUO-Renderer-Batching) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Batching) · [English](EN-CSharp-Using-ClassicUO-Renderer-Batching) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Batching) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Batching) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Batching) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Batching) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Batching) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Batching) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Batching)

# `using ClassicUO.Renderer.Batching;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Comandos gráficos agrupados en lotes.

Tipo representativo `BatchCommand`.

## Cuándo usarlo

Comprueba el tamaño de un comando al inspeccionar un lote gráfico.

## Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Batching;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

## Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Batching;

System.Console.WriteLine(typeof(BatchCommand).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Batching;

Console.WriteLine($"One batch command: {BatchCommand.SIZE} bytes");
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

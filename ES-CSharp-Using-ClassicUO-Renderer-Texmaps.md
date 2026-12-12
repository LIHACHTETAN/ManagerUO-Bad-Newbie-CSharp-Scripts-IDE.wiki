[Українська](CSharp-Using-ClassicUO-Renderer-Texmaps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Texmaps) · [English](EN-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Texmaps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Texmaps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Texmaps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Texmaps)

# `using ClassicUO.Renderer.Texmaps;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Texturas de superficie para renderizar el terreno.

Tipo representativo `Texmap`.

## Cuándo usarlo

Comprueba que el atlas inicializado proporcione una textura antes de dibujar.

## Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Texmaps;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

## Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Texmaps;

System.Console.WriteLine(typeof(Texmap).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Texmaps;

static bool HasTerrain(Texmap? atlas, uint id) =>
    atlas is not null && atlas.GetTexmap(id).Texture is not null;

Console.WriteLine(HasTerrain(null, 42));
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

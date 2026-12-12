[Українська](CSharp-Using-ClassicUO-Renderer-Lights) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Lights) · [English](EN-CSharp-Using-ClassicUO-Renderer-Lights) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Lights) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Lights) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Lights) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Lights) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Lights) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Lights) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Lights)

# `using ClassicUO.Renderer.Lights;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Texturas de iluminación del mundo del juego.

Tipo representativo `Light`.

## Cuándo usarlo

Comprueba la disponibilidad del efecto en el atlas inicializado antes de dibujarlo.

## Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Lights;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

## Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Lights;

System.Console.WriteLine(typeof(Light).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Lights;

static bool HasLightTexture(Light? atlas, uint id) =>
    atlas is not null && atlas.GetLight(id).Texture is not null;

Console.WriteLine(HasLightTexture(null, 42));
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

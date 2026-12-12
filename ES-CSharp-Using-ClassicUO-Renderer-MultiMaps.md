[Українська](CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [English](EN-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-MultiMaps)

# `using ClassicUO.Renderer.MultiMaps;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Recursos gráficos para la visualización ampliada del mapa.

Tipo representativo `MultiMap`.

## Cuándo usarlo

Crea una vista previa con el mapa y el dispositivo inicializados y libera la textura al terminar.

## Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.MultiMaps;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

## Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.MultiMaps;

System.Console.WriteLine(typeof(MultiMap).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.MultiMaps;

static int PreviewWidth(MultiMap? atlas)
{
    if (atlas is null) return 0;
    var image = atlas.GetMap(0, 128, 128, 0, 0, 128, 128);
    using var texture = image.Texture;
    return texture?.Width ?? 0;
}

Console.WriteLine(PreviewWidth(null));
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

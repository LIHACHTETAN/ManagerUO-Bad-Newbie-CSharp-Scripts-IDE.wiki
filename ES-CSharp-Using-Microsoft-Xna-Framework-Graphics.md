[Українська](CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Graphics)

# `using Microsoft.Xna.Framework.Graphics;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Dispositivos gráficos, texturas, efectos, proyección y dibujo.

Tipo representativo `Viewport`.

## Cuándo usarlo

Describe el área visible de una superposición y calcula su relación de aspecto.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Graphics;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`, `FNA.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Graphics;

System.Console.WriteLine(typeof(Viewport).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics;

var viewport = new Viewport(0, 0, 1920, 1080);
Console.WriteLine(viewport.AspectRatio);
```

## Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

[Українська](CSharp-Using-ClassicUO-Renderer-Animations) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Animations) · [English](EN-CSharp-Using-ClassicUO-Renderer-Animations) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Animations) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Animations) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Animations) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Animations) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Animations) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Animations) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Animations)

# `using ClassicUO.Renderer.Animations;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Datos de dirección y fotogramas de animaciones del juego.

Tipo representativo `AnimationDirection`.

## Cuándo usarlo

Comprueba el número de fotogramas de una dirección en un diagnóstico.

## Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Animations;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

## Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Animations;

System.Console.WriteLine(typeof(AnimationDirection).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Animations;

var direction = new AnimationDirection { FrameCount = 4 };
Console.WriteLine(direction.FrameCount);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

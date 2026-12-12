[Українська](CSharp-Using-ClassicUO-Renderer-Sounds) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Sounds) · [English](EN-CSharp-Using-ClassicUO-Renderer-Sounds) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Sounds) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Sounds) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Sounds) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Sounds) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Sounds) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Sounds) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Sounds)

# `using ClassicUO.Renderer.Sounds;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Acceso a los recursos de sonido del cliente.

Tipo representativo `Sound`.

## Cuándo usarlo

Busca el efecto cargado por ID antes de reproducirlo.

## Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Sounds;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

## Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Sounds;

System.Console.WriteLine(typeof(Sound).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Sounds;

static bool HasEffect(Sound? assets, int id) => assets?.GetSound(id) is not null;

Console.WriteLine(HasEffect(null, 42));
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

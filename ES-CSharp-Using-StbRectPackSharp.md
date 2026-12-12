[Українська](CSharp-Using-StbRectPackSharp) · [Русский](RU-CSharp-Using-StbRectPackSharp) · [English](EN-CSharp-Using-StbRectPackSharp) · [Deutsch](DE-CSharp-Using-StbRectPackSharp) · [Français](FR-CSharp-Using-StbRectPackSharp) · [Italiano](IT-CSharp-Using-StbRectPackSharp) · [Español](ES-CSharp-Using-StbRectPackSharp) · [繁體中文](ZH-TW-CSharp-Using-StbRectPackSharp) · [日本語](JA-CSharp-Using-StbRectPackSharp) · [한국어](KO-CSharp-Using-StbRectPackSharp)

# `using StbRectPackSharp;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Proporciona componentes para empaquetar rectángulos en atlas de texturas.

Tipo representativo `Packer`.

## Cuándo usarlo

Usa `Packer` en el renderizado para reservar rectángulos a varios sprites pequeños en un atlas de texturas.

## Disponibilidad en el motor

- Directiva explícita `using StbRectPackSharp;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Utility.dll`

## Ejemplo breve · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

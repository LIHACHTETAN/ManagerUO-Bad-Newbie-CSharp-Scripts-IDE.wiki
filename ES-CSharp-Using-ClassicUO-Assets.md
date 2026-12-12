[Українська](CSharp-Using-ClassicUO-Assets) · [Русский](RU-CSharp-Using-ClassicUO-Assets) · [English](EN-CSharp-Using-ClassicUO-Assets) · [Deutsch](DE-CSharp-Using-ClassicUO-Assets) · [Français](FR-CSharp-Using-ClassicUO-Assets) · [Italiano](IT-CSharp-Using-ClassicUO-Assets) · [Español](ES-CSharp-Using-ClassicUO-Assets) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Assets) · [日本語](JA-CSharp-Using-ClassicUO-Assets) · [한국어](KO-CSharp-Using-ClassicUO-Assets)

# `using ClassicUO.Assets;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Cargadores de gráficos, animaciones, mapas, paletas y baldosas.

Tipo representativo `TileFlag`.

## Cuándo usarlo

Consulta las propiedades de una baldosa con TileFlag en una herramienta de recursos.

## Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Assets;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Assets.dll`

## Ejemplo breve · .cs

```csharp
using ClassicUO.Assets;

System.Console.WriteLine(typeof(TileFlag).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Assets;

var flags = TileFlag.Surface | TileFlag.Impassable;
Console.WriteLine((flags & TileFlag.Surface) != 0);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

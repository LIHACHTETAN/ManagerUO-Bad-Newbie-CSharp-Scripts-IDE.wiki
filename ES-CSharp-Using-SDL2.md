[Українська](CSharp-Using-SDL2) · [Русский](RU-CSharp-Using-SDL2) · [English](EN-CSharp-Using-SDL2) · [Deutsch](DE-CSharp-Using-SDL2) · [Français](FR-CSharp-Using-SDL2) · [Italiano](IT-CSharp-Using-SDL2) · [Español](ES-CSharp-Using-SDL2) · [繁體中文](ZH-TW-CSharp-Using-SDL2) · [日本語](JA-CSharp-Using-SDL2) · [한국어](KO-CSharp-Using-SDL2)

# `using SDL2;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Expone la interfaz nativa de SDL 2 que utiliza el componente de renderizado y entrada.

Tipo representativo `SDL`.

## Cuándo usarlo

Comprueba el enlace `SDL` de SDL 2 en una prueba del cliente gráfico para identificar el proveedor nativo de ventanas y entrada.

## Disponibilidad en el motor

- Directiva explícita `using SDL2;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

## Ejemplo breve · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

[Українська](CSharp-Using-SDL3) · [Русский](RU-CSharp-Using-SDL3) · [English](EN-CSharp-Using-SDL3) · [Deutsch](DE-CSharp-Using-SDL3) · [Français](FR-CSharp-Using-SDL3) · [Italiano](IT-CSharp-Using-SDL3) · [Español](ES-CSharp-Using-SDL3) · [繁體中文](ZH-TW-CSharp-Using-SDL3) · [日本語](JA-CSharp-Using-SDL3) · [한국어](KO-CSharp-Using-SDL3)

# `using SDL3;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Expone la interfaz nativa de SDL 3 para un componente compatible de gráficos y entrada.

Tipo representativo `SDL`.

## Cuándo usarlo

Comprueba el enlace `SDL` de SDL 3 para validar la configuración del proveedor y la compatibilidad de la biblioteca nativa.

## Disponibilidad en el motor

- Directiva explícita `using SDL3;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

## Ejemplo breve · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

[Українська](CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Input-Touch)

# `using Microsoft.Xna.Framework.Input.Touch;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contactos táctiles, gestos y características del dispositivo táctil.

Tipo representativo `TouchLocationState`.

## Cuándo usarlo

Procesa las transiciones entre presionar, mover y soltar en un adaptador de entrada.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Input.Touch;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Input.Touch;

System.Console.WriteLine(typeof(TouchLocationState).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Input.Touch;

TouchLocationState state = TouchLocationState.Pressed;
Console.WriteLine(state == TouchLocationState.Pressed);
```

## Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

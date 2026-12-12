[Українська](CSharp-Using-Microsoft-Xna-Framework-Input) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Input) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Input) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Input) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Input) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Input) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Input) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Input) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Input) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Input)

# `using Microsoft.Xna.Framework.Input;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Teclado, mando, ratón y sus estados.

Tipo representativo `Keys`.

## Cuándo usarlo

Representa un atajo en el modelo de asignaciones antes de leer la entrada física.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Input;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Input;

System.Console.WriteLine(typeof(Keys).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Input;

Keys hotkey = Keys.F5;
Console.WriteLine(hotkey);
```

## Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

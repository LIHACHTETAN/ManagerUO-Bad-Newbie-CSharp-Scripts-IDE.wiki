[Українська](CSharp-Using-Microsoft-Xna-Framework-Content) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Content) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Content) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Content) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Content) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Content) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Content) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Content) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Content) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Content)

# `using Microsoft.Xna.Framework.Content;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Carga de recursos compilados y metadatos de serialización de XNA/FNA.

Tipo representativo `ContentSerializerAttribute`.

## Cuándo usarlo

Consulta las opciones de un modelo de contenido antes de inicializar el sistema gráfico o de audio.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Content;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Content;

System.Console.WriteLine(typeof(ContentSerializerAttribute).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Content;

var field = new ContentSerializerAttribute { Optional = true };
Console.WriteLine(field.Optional);
```

## Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

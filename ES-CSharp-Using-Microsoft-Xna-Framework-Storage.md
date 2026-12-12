[Українська](CSharp-Using-Microsoft-Xna-Framework-Storage) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Storage) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Storage) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Storage) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Storage) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Storage)

# `using Microsoft.Xna.Framework.Storage;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Dispositivos de almacenamiento y contenedores de datos compatibles con XNA.

Tipo representativo `StorageContainer`.

## Cuándo usarlo

Identifica la API de guardado de una aplicación portada. Acceder a los datos requiere inicializar el contenedor.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Storage;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Storage;

System.Console.WriteLine(typeof(StorageContainer).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Storage;

Console.WriteLine(typeof(StorageContainer).FullName);
```

## Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`

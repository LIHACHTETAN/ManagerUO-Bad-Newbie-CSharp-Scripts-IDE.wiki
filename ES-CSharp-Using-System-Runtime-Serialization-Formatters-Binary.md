[Українська](CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters-Binary)

# `using System.Runtime.Serialization.Formatters.Binary;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Identifica la API obsoleta de BinaryFormatter para tareas de migración.

Tipo representativo `BinaryFormatter`.

## Cuándo usarlo

Al migrar un formato heredado, localiza `BinaryFormatter` y planifica un reemplazo compatible con un esquema explícito.

En .NET 10, los métodos de serialización integrados de BinaryFormatter producen PlatformNotSupportedException.

## Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Serialization.Formatters.Binary;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Runtime.Serialization.Formatters.dll`
- El ensamblado reenvía tipos a otra DLL `System.Runtime.Serialization.Formatters.dll`

## Ejemplo breve · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

## Temas relacionados

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

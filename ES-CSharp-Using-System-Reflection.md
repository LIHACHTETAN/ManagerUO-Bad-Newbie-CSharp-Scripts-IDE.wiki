[Українська](CSharp-Using-System-Reflection) · [Русский](RU-CSharp-Using-System-Reflection) · [English](EN-CSharp-Using-System-Reflection) · [Deutsch](DE-CSharp-Using-System-Reflection) · [Français](FR-CSharp-Using-System-Reflection) · [Italiano](IT-CSharp-Using-System-Reflection) · [Español](ES-CSharp-Using-System-Reflection) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection) · [日本語](JA-CSharp-Using-System-Reflection) · [한국어](KO-CSharp-Using-System-Reflection)

# `using System.Reflection;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Inspecciona tipos, atributos, constructores y miembros de CLR.

Tipo representativo `BindingFlags`.

## Cuándo usarlo

Busca propiedades de un tipo conocido en ejecución con `GetProperty` y `BindingFlags` explícitos, y contempla que no haya coincidencias.

## Disponibilidad en el motor

- Directiva explícita `using System.Reflection;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- El ensamblado reenvía tipos a otra DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

## Temas relacionados

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

[Українська](CSharp-Using-System-ComponentModel) · [Русский](RU-CSharp-Using-System-ComponentModel) · [English](EN-CSharp-Using-System-ComponentModel) · [Deutsch](DE-CSharp-Using-System-ComponentModel) · [Français](FR-CSharp-Using-System-ComponentModel) · [Italiano](IT-CSharp-Using-System-ComponentModel) · [Español](ES-CSharp-Using-System-ComponentModel) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel) · [日本語](JA-CSharp-Using-System-ComponentModel) · [한국어](KO-CSharp-Using-System-ComponentModel)

# `using System.ComponentModel;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Componentes, descriptores de propiedades y convertidores.

Tipo representativo `TypeDescriptor`.

## Cuándo usarlo

Convierte un ajuste mediante el convertidor registrado con una referencia cultural explícita.

## Disponibilidad en el motor

- Directiva explícita `using System.ComponentModel;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.Win32.Primitives.dll`, `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.ComponentModel;

System.Console.WriteLine(typeof(TypeDescriptor).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.ComponentModel;

var converter = TypeDescriptor.GetConverter(typeof(int));
Console.WriteLine(converter.ConvertFromInvariantString("42"));
```

## Temas relacionados

- [Microsoft Learn · System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-10.0`

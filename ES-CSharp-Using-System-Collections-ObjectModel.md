[Українська](CSharp-Using-System-Collections-ObjectModel) · [Русский](RU-CSharp-Using-System-Collections-ObjectModel) · [English](EN-CSharp-Using-System-Collections-ObjectModel) · [Deutsch](DE-CSharp-Using-System-Collections-ObjectModel) · [Français](FR-CSharp-Using-System-Collections-ObjectModel) · [Italiano](IT-CSharp-Using-System-Collections-ObjectModel) · [Español](ES-CSharp-Using-System-Collections-ObjectModel) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-ObjectModel) · [日本語](JA-CSharp-Using-System-Collections-ObjectModel) · [한국어](KO-CSharp-Using-System-Collections-ObjectModel)

# `using System.Collections.ObjectModel;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Envoltorios de colección con avisos de cambios.

Tipo representativo `ObservableCollection<T>`.

## Cuándo usarlo

Actualiza una lista de interfaz al agregarse un elemento.

## Disponibilidad en el motor

- Directiva explícita `using System.Collections.ObjectModel;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.Collections.ObjectModel;

System.Console.WriteLine(typeof(ObservableCollection<int>).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections.ObjectModel;

var lines = new ObservableCollection<string>();
lines.CollectionChanged += (_, change) => Console.WriteLine(change.Action);
lines.Add("Ready");
```

## Temas relacionados

- [Microsoft Learn · System.Collections.ObjectModel](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel?view=net-10.0`

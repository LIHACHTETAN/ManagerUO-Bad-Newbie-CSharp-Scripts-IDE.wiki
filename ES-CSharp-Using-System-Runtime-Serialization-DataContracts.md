[Українська](CSharp-Using-System-Runtime-Serialization-DataContracts) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-DataContracts) · [English](EN-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Français](FR-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Español](ES-CSharp-Using-System-Runtime-Serialization-DataContracts) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-DataContracts) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-DataContracts) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-DataContracts)

# `using System.Runtime.Serialization.DataContracts;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene la infraestructura para los metadatos de contratos de datos.

Tipo representativo `DataContract`.

## Cuándo usarlo

Inspecciona `DataContract` para diagnosticar el serializador o la compatibilidad del ensamblado con la representación del contrato.

## Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Serialization.DataContracts;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.DataContractSerialization.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.DataContractSerialization.dll`

## Ejemplo breve · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

## Temas relacionados

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

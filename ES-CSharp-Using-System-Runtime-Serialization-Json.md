[Українська](CSharp-Using-System-Runtime-Serialization-Json) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Json) · [English](EN-CSharp-Using-System-Runtime-Serialization-Json) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Json) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Json) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Json) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Json) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Json) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Json)

# `using System.Runtime.Serialization.Json;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Lee y escribe JSON para código basado en contratos de datos.

Tipo representativo `DataContractJsonSerializer`.

## Cuándo usarlo

Usa `DataContractJsonSerializer` para mantener la compatibilidad con un cliente que ya depende de su representación JSON.

## Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Serialization.Json;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.DataContractSerialization.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

## Ejemplo breve · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

## Temas relacionados

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

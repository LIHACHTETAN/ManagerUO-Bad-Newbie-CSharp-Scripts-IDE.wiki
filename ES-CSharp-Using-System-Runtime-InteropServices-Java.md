[Українська](CSharp-Using-System-Runtime-InteropServices-Java) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Java) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Java) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Java) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Java) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Java) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Java) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Java) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Java) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Java)

# `using System.Runtime.InteropServices.Java;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Proporciona infraestructura de CLR para la interoperabilidad con el entorno de ejecución de Java.

Tipo representativo `JavaMarshal`.

## Cuándo usarlo

Consulta `JavaMarshal` si un adaptador debe pasar valores entre .NET y Java en un entorno que proporciona el puente.

## Disponibilidad en el motor

- Directiva explícita `using System.Runtime.InteropServices.Java;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

## Ejemplo breve · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

## Temas relacionados

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

[Українська](CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [English](EN-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-JavaScript)

# `using System.Runtime.InteropServices.JavaScript;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Conecta .NET y JavaScript en navegadores o entornos WebAssembly compatibles.

Tipo representativo `JSImportAttribute`.

## Cuándo usarlo

Aplica `JSImport` a la declaración parcial correspondiente para llamar a una función de un módulo JavaScript importado desde una aplicación .NET en el navegador.

## Disponibilidad en el motor

- Directiva explícita `using System.Runtime.InteropServices.JavaScript;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Runtime.InteropServices.JavaScript.dll`

## Ejemplo breve · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

## Temas relacionados

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

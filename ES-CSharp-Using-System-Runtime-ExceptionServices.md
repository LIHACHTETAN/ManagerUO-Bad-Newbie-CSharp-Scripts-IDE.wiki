[Українська](CSharp-Using-System-Runtime-ExceptionServices) · [Русский](RU-CSharp-Using-System-Runtime-ExceptionServices) · [English](EN-CSharp-Using-System-Runtime-ExceptionServices) · [Deutsch](DE-CSharp-Using-System-Runtime-ExceptionServices) · [Français](FR-CSharp-Using-System-Runtime-ExceptionServices) · [Italiano](IT-CSharp-Using-System-Runtime-ExceptionServices) · [Español](ES-CSharp-Using-System-Runtime-ExceptionServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-ExceptionServices) · [日本語](JA-CSharp-Using-System-Runtime-ExceptionServices) · [한국어](KO-CSharp-Using-System-Runtime-ExceptionServices)

# `using System.Runtime.ExceptionServices;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Transfiere información de excepciones y conserva los detalles de su propagación.

Tipo representativo `ExceptionDispatchInfo`.

## Cuándo usarlo

Usa `ExceptionDispatchInfo.Capture` para volver a lanzar una excepción más tarde conservando la información de su pila original.

## Disponibilidad en el motor

- Directiva explícita `using System.Runtime.ExceptionServices;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.ExceptionServices;
using System;

try { throw new InvalidOperationException("example"); }
catch (Exception error)
{
    var captured = ExceptionDispatchInfo.Capture(error);
    Console.WriteLine(captured.SourceException.Message);
}
```

## Temas relacionados

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

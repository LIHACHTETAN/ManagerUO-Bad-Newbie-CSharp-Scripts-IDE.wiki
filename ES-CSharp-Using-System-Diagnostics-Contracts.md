[Українська](CSharp-Using-System-Diagnostics-Contracts) · [Русский](RU-CSharp-Using-System-Diagnostics-Contracts) · [English](EN-CSharp-Using-System-Diagnostics-Contracts) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Contracts) · [Français](FR-CSharp-Using-System-Diagnostics-Contracts) · [Italiano](IT-CSharp-Using-System-Diagnostics-Contracts) · [Español](ES-CSharp-Using-System-Diagnostics-Contracts) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Contracts) · [日本語](JA-CSharp-Using-System-Diagnostics-Contracts) · [한국어](KO-CSharp-Using-System-Diagnostics-Contracts)

# `using System.Diagnostics.Contracts;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Anotaciones heredadas de Code Contracts y categorías de error.

Tipo representativo `ContractFailureKind`.

## Cuándo usarlo

Interpreta fallos de código existente que usa precondiciones, poscondiciones o invariantes.

## Disponibilidad en el motor

- Directiva explícita `using System.Diagnostics.Contracts;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

## Ejemplo breve · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

## Temas relacionados

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`

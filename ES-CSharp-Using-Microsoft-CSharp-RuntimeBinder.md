[Українська](CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Русский](RU-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [English](EN-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Deutsch](DE-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Français](FR-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Italiano](IT-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Español](ES-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [日本語](JA-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [한국어](KO-CSharp-Using-Microsoft-CSharp-RuntimeBinder)

# `using Microsoft.CSharp.RuntimeBinder;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Enlace en ejecución de operaciones dinámicas de C#.

Tipo representativo `RuntimeBinderException`.

## Cuándo usarlo

Controla RuntimeBinderException si falta un miembro esperado.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.CSharp.RuntimeBinder;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.CSharp.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.CSharp.RuntimeBinder;

System.Console.WriteLine(typeof(RuntimeBinderException).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.CSharp.RuntimeBinder;

dynamic value = "ore";
try { Console.WriteLine(value.MissingName); }
catch (RuntimeBinderException) { Console.WriteLine("Member unavailable"); }
```

## Temas relacionados

- [Microsoft Learn · Microsoft.CSharp.RuntimeBinder](https://learn.microsoft.com/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0`

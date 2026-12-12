[Українська](CSharp-Using-InjectionScript-Debugging) · [Русский](RU-CSharp-Using-InjectionScript-Debugging) · [English](EN-CSharp-Using-InjectionScript-Debugging) · [Deutsch](DE-CSharp-Using-InjectionScript-Debugging) · [Français](FR-CSharp-Using-InjectionScript-Debugging) · [Italiano](IT-CSharp-Using-InjectionScript-Debugging) · [Español](ES-CSharp-Using-InjectionScript-Debugging) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Debugging) · [日本語](JA-CSharp-Using-InjectionScript-Debugging) · [한국어](KO-CSharp-Using-InjectionScript-Debugging)

# `using InjectionScript.Debugging;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Representa instantáneas del depurador, llamadas observadas y puntos de interrupción.

Tipo representativo `DebugVariableSnapshot`.

## Cuándo usarlo

Usa `DebugVariableSnapshot` para mostrar en el depurador el valor capturado de una variable en un punto de interrupción.

## Disponibilidad en el motor

- Directiva explícita `using InjectionScript.Debugging;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `InjectionScript.dll`

## Ejemplo breve · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

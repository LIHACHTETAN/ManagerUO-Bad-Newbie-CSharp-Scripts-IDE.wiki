[Українська](CSharp-Using-InjectionScript-Runtime-State) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-State) · [English](EN-CSharp-Using-InjectionScript-Runtime-State) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-State) · [Français](FR-CSharp-Using-InjectionScript-Runtime-State) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-State) · [Español](ES-CSharp-Using-InjectionScript-Runtime-State) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-State) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-State) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-State)

# `using InjectionScript.Runtime.State;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene el estado de ejecución de scripts, las listas con nombre y los conjuntos de equipo guardados.

Tipo representativo `InjectionRuntimeState`.

## Cuándo usarlo

Inspecciona `InjectionRuntimeState` en pruebas del motor que comprueben cuánto duran las listas con nombre o los conjuntos de equipo guardados.

## Disponibilidad en el motor

- Directiva explícita `using InjectionScript.Runtime.State;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `InjectionScript.dll`

## Ejemplo breve · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

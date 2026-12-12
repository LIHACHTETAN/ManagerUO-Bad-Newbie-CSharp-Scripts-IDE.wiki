[Українська](CSharp-Using-InjectionScript-Runtime) · [Русский](RU-CSharp-Using-InjectionScript-Runtime) · [English](EN-CSharp-Using-InjectionScript-Runtime) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime) · [Français](FR-CSharp-Using-InjectionScript-Runtime) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime) · [Español](ES-CSharp-Using-InjectionScript-Runtime) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime) · [日本語](JA-CSharp-Using-InjectionScript-Runtime) · [한국어](KO-CSharp-Using-InjectionScript-Runtime)

# `using InjectionScript.Runtime;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene los contratos de compatibilidad con Injection para las llamadas del juego, el estado y el movimiento.

Tipo representativo `FollowComparison`.

## Cuándo usarlo

Usa `FollowComparison` cuando una condición de parada de `Follow` compare una altura o una distancia con un umbral.

## Disponibilidad en el motor

- Directiva explícita `using InjectionScript.Runtime;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `InjectionScript.dll`

## Ejemplo breve · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

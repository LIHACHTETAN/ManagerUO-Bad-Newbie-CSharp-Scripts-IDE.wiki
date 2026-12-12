[Українська](CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [English](EN-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Français](FR-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Español](ES-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-ObjectTypes)

# `using InjectionScript.Runtime.ObjectTypes;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Describe los tipos y miembros del catálogo de objetos nativos del motor.

Tipo representativo `NativeObjectTypeInfo`.

## Cuándo usarlo

Consulta `NativeObjectTypeInfo` cuando el autocompletado o la documentación deban mostrar la factoría y los miembros registrados de un objeto del motor.

## Disponibilidad en el motor

- Directiva explícita `using InjectionScript.Runtime.ObjectTypes;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `InjectionScript.dll`

## Ejemplo breve · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

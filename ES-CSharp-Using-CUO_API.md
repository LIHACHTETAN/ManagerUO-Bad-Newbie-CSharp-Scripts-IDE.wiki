[Українська](CSharp-Using-CUO_API) · [Русский](RU-CSharp-Using-CUO_API) · [English](EN-CSharp-Using-CUO_API) · [Deutsch](DE-CSharp-Using-CUO_API) · [Français](FR-CSharp-Using-CUO_API) · [Italiano](IT-CSharp-Using-CUO_API) · [Español](ES-CSharp-Using-CUO_API) · [繁體中文](ZH-TW-CSharp-Using-CUO_API) · [日本語](JA-CSharp-Using-CUO_API) · [한국어](KO-CSharp-Using-CUO_API)

# `using CUO_API;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Define las funciones de retorno de bajo nivel de los complementos y los tipos de interoperabilidad del adaptador del cliente.

Tipo representativo `OnCastSpell`.

## Cuándo usarlo

Comprueba la firma de `OnCastSpell` cuando la función de lanzamiento de hechizos del complemento deba ajustarse a la versión del cliente.

## Disponibilidad en el motor

- Directiva explícita `using CUO_API;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuoapi.dll`

## Ejemplo breve · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

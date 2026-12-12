[Українська](CSharp-Using-ClassicUO) · [Русский](RU-CSharp-Using-ClassicUO) · [English](EN-CSharp-Using-ClassicUO) · [Deutsch](DE-CSharp-Using-ClassicUO) · [Français](FR-CSharp-Using-ClassicUO) · [Italiano](IT-CSharp-Using-ClassicUO) · [Español](ES-CSharp-Using-ClassicUO) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO) · [日本語](JA-CSharp-Using-ClassicUO) · [한국어](KO-CSharp-Using-ClassicUO)

# `using ClassicUO;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Tipos básicos que conectan el cliente gráfico con su host.

Tipo representativo `HostBindings`.

## Cuándo usarlo

Identifica el adaptador de cliente de una compilación con HostBindings.

## Disponibilidad en el motor

- Directiva explícita `using ClassicUO;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuo.dll`

## Ejemplo breve · .cs

```csharp
using ClassicUO;

System.Console.WriteLine(typeof(HostBindings).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO;

Console.WriteLine(typeof(HostBindings).Assembly.GetName().Name);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)

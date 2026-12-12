[Українська](CSharp-Using-ZLibNative) · [Русский](RU-CSharp-Using-ZLibNative) · [English](EN-CSharp-Using-ZLibNative) · [Deutsch](DE-CSharp-Using-ZLibNative) · [Français](FR-CSharp-Using-ZLibNative) · [Italiano](IT-CSharp-Using-ZLibNative) · [Español](ES-CSharp-Using-ZLibNative) · [繁體中文](ZH-TW-CSharp-Using-ZLibNative) · [日本語](JA-CSharp-Using-ZLibNative) · [한국어](KO-CSharp-Using-ZLibNative)

# `using ZLibNative;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Encapsula la compresión zlib para el código de integración nativa del motor.

Tipo representativo `ZLIBStream`.

## Cuándo usarlo

Comprueba el ensamblado que define `ZLIBStream` para identificar el contenedor de compresión nativo que carga el cliente.

## Disponibilidad en el motor

- Directiva explícita `using ZLibNative;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Utility.dll`

## Ejemplo breve · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
